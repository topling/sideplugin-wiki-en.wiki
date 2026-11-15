# ToplingDB: Crash-Safe and RangeDel

[中文版](https://github.com/topling/rockside/wiki/Range-Delete)

## Background

In ToplingDB, [crash-safe recovery](Crash-Safe-Recovery) works by converting the mempool inside a memtable directly into an SST. Both [CSPP MemTable](CSPP-MemTable) and [OffsetSkipList](Wait-Free-Reads-and-Crash-Safe) support it. Whether recovery can take the crash-safe path is decided by one test over the whole memtable: the entire memtable must be able to go through [ConvertToSST](CSPP-MemTable#2-convert-memtable-into-sst-directly).

Range Delete cannot follow: one tombstone takes the whole memtable out of ConvertToSST's reach. That is the problem.

## 1. One Table Outside, Two Tables Inside

Start with the inside of a memtable.

To the outside, a MemTable is one view: one Add, one Get, one iterator; the caller sees one table. Inside, it wraps two MemTableReps: table_ holds point keys, range_del_table_ holds Range Deletes, each with its own implementation. This structure comes from RocksDB: one table outside, two tables inside. point keys go into one table, Range Deletes into the other.

The two tables were never treated alike. The point-key table is built by the memtable factory the user configures — CSPP, OffsetSkipList, whatever is chosen. The Range Delete table is a plain SkipList supplied by MemTable itself. Range Delete is not a common operation, and ToplingDB's CSPP and OffsetSkipList had until now optimized only the main rep; this one was left untouched.

The mismatch lies here. From the outside there is one memtable, and the qualification test is applied to the whole memtable. What decides the qualification, however, is the unoptimized table inside. That SkipList can store tombstones, but it cannot do two things: it cannot serve as a WAL index, and it cannot be converted into an SST. So as long as it is non-empty, ConvertToSST cannot run, and the whole memtable falls back to BuildTable.

![Figure 1: Before, two tables, two kinds of memory](image/range-delete/fig1-before.png)

Figure 1: Before, two tables, two kinds of memory.

This is not a matter of being slower; it is a matter of route. The qualification test asked for two conditions at once:

```
SupportConvertToSST() = support_convert_to_sst_ && is_range_del_table_empty_
```

A single tombstone knocks the whole memtable off the fast path. For the same reason, crash-safe recovery could not cover DeleteRange, and the documentation had to state plainly: "DeleteRange is not covered."

The root cause is not those two conditions; it is ownership. A Range Delete is an ordinary key with a user key, a seqno, and a value, yet when it is written into a memtable, it is not written into the memtable's mempool. Patching one downstream site after another cannot produce an owner.

## 2. Whoever Owns the Pool Owns the Data

There is only one fundamental fix: whoever owns the pool owns the data in it. This is not patching; under the crash-safe goal, it is the only way. The rep itself must provide the range del table.

Add a virtual function to MemTableRep: CreateRangeDelMemTableRep(), returning null by default. When it returns null, MemTable falls back to the plain SkipList as before — a rep that does not implement this contract behaves exactly as it did. That is the old path, and it is the compatibility guarantee.

Reps that support the contract each use their own pool:

- CSPP opens another root in its own [trie](Crash-Safe-Parallel-Patricia); Range Delete and point keys share one mempool, and the root number is written into the crash-safe header.
- OffsetSkipList pulls another list in the same mempool; the head pointer is written into the pool header, and the count is kept separately.

The object returned to MemTable is a proxy. Insert delegates to the main rep's range del insert, Contains to the corresponding root or list in the main rep, GetIterator to the corresponding iterator of the main rep, and ApproximateNumEntries reports the main rep's range del count. ApproximateMemoryUsage reports zero — the memory already belongs to the main rep's pool, and one account must not be counted twice. Lifecycle notifications such as MarkReadOnly and MarkFlushed go only to the main rep; the proxy does not participate.

![Figure 2: Now, one pool, one file](image/range-delete/fig2-after.png)

Figure 2: Now, one pool, one file.

With the main line in hand, everything falls into place. Range Delete in a memtable is now ordinary content of the rep: it can serve as a log index, it can be written into the file by ConvertToSST, and it can be recovered together with the pool. On the flush side, only one qualification test changes: ConvertToSST now requires only support_convert_to_sst_, no longer requiring the range del table to be empty.

Getting the table back into the pool solves only qualification. What form it takes when written, the boundary and the accounts when persisted, how recovery works after a crash, and how transactions replay — all still have to be worked through segment by segment along the same path. These four are not four new issues; they are four sides of one decision. Start with the write.

## 3. Who Owns the Hint, and What the Value Holds

The second rep object was always there. The first thing to settle on the write path is the hint.

A hint is a buffer a writer borrows from the main rep: borrowed at Add, returned at FinishHint. There is only one place to return it: the main rep. But Range Delete has its own rep object — formerly a SkipList attached on the side, now a proxy on the main rep. Either way, it is a second object. Add, written in the old style of "give it to whoever inserts," handed the same borrowed hint to that object as well. At that time, one hint slot was read and written by two reps, each according to its own type. SkipList stored a Splice; the main rep stored its own token; each treated the other's pointer as its own. When the main rep is CSPP or OffsetSkipList, the hint holds the main rep's token, and handing it to Range Delete's SkipList produces SIGSEGV.

The fault is not in the hint; it is that ownership was never drawn. The hint holds a token belonging to the point-key writer. Range Delete is not a point-key insert into the main rep; it has no right to borrow the hint, and it must not return it. There is only one rule: the hint goes only to the main rep, and Range Delete always uses a hint-free insert. On the serial path, only `table == table_` carries a hint; on the concurrent path, `table != table_` switches to a hint-free insert. Both places state the same rule. The rule is verified over 24 combinations: two reps, three value forms (an in-memory value, and short and plain WAL references), two values of `token_use_idle`, and the serial and concurrent insert paths — 24 combinations in all. Each batch interleaves Put, DeleteRange, and Put.

The hint answers "who borrows"; the value answers "what is stored." The old code kept a special case for Range Delete: the value was forced back to the real bytes. The reason was plain: that SkipList could store only in-memory values. Now the range del table lives in the main rep's pool and accepts the same value forms as point keys. That line must be deleted. In [log-index mode](CSPP-MemTable#3-memtable_as_log_index), a tombstone's end key is also a WAL reference, not bytes resident in memory.

Once the value is a reference, persisting it means restoring the reference to bytes. The write segment is settled; next, persistence.

## 4. Persistence Has Two Things: Boundary and Accounts

ConvertToSST turns the memtable's mempool into a file. Two things must be settled first: the boundary and the accounts. The boundary decides which keys the file covers; the accounts decide how readers and compaction use the file.

### 1. Boundary: the end key is exclusive, visibility ends at pubseq

The first task is to map WAL references into bytes. During flush, the mappings were already built when the data was written; during recovery, they must be rebuilt, which is left to the next section. Only when the mapping is in place can the end key be read and the file boundary computed. The boundary looks at the end key: it is an exclusive user key, and when converted to an internal key it carries the maximum sequence number. Only visible tombstones participate in the boundary — visibility ends at pubseq (publish sequence).

### 2. Accounting: visible counts exactly, physical counts may err

With the byte restoration settled, the counting rules must also be settled. This account is not an implementation detail; it is a design decision. There is one principle: be as cheap as possible while preserving the key information. pubseq masking makes the physical count larger than the visible count; that difference is accepted. For the two kinds of entries, there are two algorithms.

**(1) Range Delete counts exactly.** It has few entries. Flush uses the count recorded at insertion; recovery walks the root or list under pubseq. Both are cheap. At flush time everything in the memtable is visible, so the insertion count is the visible count in the file; a recovered pool may stop at pubseq, which is why the root or list must be walked. The result is the exact visible tombstone count: tombstones blocked by pubseq are outside the visible range and are not counted.

**(2) point keys accept error.** pubseq is the publication boundary recovery trusts; entries with a seqno above it are invisible during recovery. But stats increment at insertion time: the writer links the entry into the pool, then increments its own stats, without asking pubseq. If the crash stops before the publication boundary, the entry may already be in the pool and the stats may already have been incremented, while pubseq does not cover it. This is the account recovery sees: the pool holds more entries than are visible; the stats totals may also exceed the entries that were already accounted for.

Which entries are extra cannot be told from the stats. They hold counts per writer and per WAL, with no per-entry seqno; pubseq may also cut through the middle of a WAL, so subtracting by WAL cannot cleanly remove them either. To learn which entry crossed pubseq, one must go back to the pool and look entry by entry. point keys are numerous; looking entry by entry amounts to scanning the whole pool, and the main recovery path should not pay that price for one count. Range Deletes are few; walking the root or list once, with the iterator filtering by pubseq, costs little — and this count does not go through stats. Thus, in the same pool, two numbers have different accounting: num_range_deletions is the exact visible count, while num_entries is a physical count.

![Figure 3: One pool, two accounts](image/range-delete/fig3-accounts.png)

Figure 3: One pool, two accounts.

**(3) The error is acceptable and is paid only on the crash path.** stats may be inexact. This is not data corruption; it is an acceptable error, a design decision. The physical count answers "how many entries were written into the pool"; the visible count answers "how many are visible now." In normal operation, when flush sees the whole memtable as visible, the two are equal; only crash recovery, with in-flight entries beyond pubseq, can make the physical count exceed the visible count. Visibility is decided by pubseq, not by stats: extra entries do not become visible because of the error, and visible entries do not disappear because of it. stats are not the data; if the statistics are wrong, the data is still the data. The error falls only on physical counts; Range Delete has its own num_range_deletions, counted exactly by visibility, and is unaffected.

This error is paid only on the crash path, and is almost imperceptible: it does not grow with the pool, only with the writes not yet published at the moment of the crash. To erase it, stats would have to be fine-grained enough to be split by pubseq; otherwise recovery can only scan the entire pool. The former adds a fine-grained account to every write; the latter slows down every recovery. Accepting the error buys a large gain in the normal case: the write path always increments TLS counters and never touches a shared atomic; recovery only sums along the chain and never scans the pool for point keys. The larger the pool and the more writers, the larger the gain.

**(4) The remaining fields follow physical accounting.** Anyone who checks num_entries against visible entries will find a mismatch; the mismatch does not mean the account is wrong, but that the question was wrong. The stats' num_deletions (the point-delete count), num_user_keys, raw_key_size, raw_value_size, and so on are also physical quantities. During recovery conversion, only the visible Range Delete count is merged into TableProperties' num_deletions; the other fields are not corrected.

### 3. Bookkeeping: stats follow the writer, file accounts are translated at conversion

The running account kept during writes cannot live only in MemTable's atomic variables. There are two reasons. First, after a crash the MemTable object is gone and only the pool file remains. The account must be kept in the pool so that it can be recovered with the pool. Second, writes are multi-threaded and concurrent. A single shared counter makes every writer contend for the same cache line, bouncing it on every insert. Counting must not become an overhead.

So each FileMmap writer's TLS occupies a fixed stats block in the pool. A writer modifies only its own block; all counting is a plain increment, touching no shared atomic variable. How many writers there are and when they arrive is unknown in advance. The blocks are not a fixed-size array; each block carries a next pointer and is linked into a chain at the pool header with CAS on first use. FileMmap blocks are never reclaimed; when a writer exits, its account remains in the pool. At flush time the writer tokens are still alive, so the counts and bytes of each WAL are summed along the tokens and written into the pool header. At recovery time the tokens are gone with the process, so the whole account can only be summed along the chain: num_entries, byte counts, per-WAL counts, and so on, all at once. The chain is the index left for recovery.

The exact user-key count is also kept in this stats block. Only a new key increments it: CSPP does so when inserting a new key at the main root, and OffsetSkipList when inserting a new key into a non-range-del list. Duplicate versions take the duplicate path and do not increment; Range Deletes go to the range del root or range del list and do not increment either. Flush sums along tokens; recovery sums along the chain; the total is written into the pool header and does not rely on TableProperties. This exactness is exactness within the pool: new keys beyond pubseq are included too. It serves the index and memory layout, not the visible view.

After counting comes bookkeeping. The first account written into the file is TableProperties. This flush path no longer detours through BuildTable, so memtable must fill in these fields itself. Upstream's field names have one mismatch: MemTable's num_deletes excludes Range Delete, while TableProperties' num_deletions includes it; copying by name loses one entry. The flush side translates once:

```
num_range_deletions = memtable->num_range_deletes()
num_deletions       = memtable->num_deletes() + memtable->num_range_deletes()
```

The reason for the mismatch is left to the complaint section at the end; here we only need the numbers to be right.

Recovery accounting is the same: before conversion, the visible tombstone count is merged into num_deletions; the point-delete part comes from stats and remains a physical count. In the converted file, tombstones and point keys share one pool and one file. TableProperties holds the counts; the pool header holds the root or list head.

Memory has only one account as well. The proxy reports zero, and the main rep reports the whole pool. ShouldFlushNow asks for its memory usage only when the range del table is non-empty; an empty table is not touched, and the proxy's zero is not counted twice. One pool, one account — this is the precondition for the numbers to agree.

A crash must also respect this chain. Before a WAL slot is published, the entry is first recorded in the writer's own stats slot; recovery trusts that every published slot carries its own statistics. Reverse the order, and the WAL account recovered is one entry short. If a crash interrupts an in-flight insertion, num_entries may also be off by one.

![Figure 4: TLS stats and WAL slots](image/range-delete/fig4-stats.png)

Figure 4: TLS stats and WAL slots.

The file is written; it must also survive a crash.

## 5. After the Crash, the Pool Is Still There

The essence of crash-safe recovery is: after a process crash, convert the mempool left in the file directly into an SST and replay only the tail of the WAL. Range Delete lives in the pool, so during conversion it is persisted with the pool. Recovery first sums the counts of all writers along the stats chain — this step does not filter by pubseq, so it yields the physical account; then it takes the root or list head from the pool header and walks it to count visible tombstones, yielding the exact Range Delete count. If the count is greater than zero, every WAL recorded in the pool header is mapped again, and the end keys referenced by the WAL are decoded. The conversion that follows is the same step as flush; the counts and boundary are written into the file metadata.

![Figure 5: Crash recovery flow](image/range-delete/fig5-recovery.png)

Figure 5: Crash recovery flow.

Afterward the file is opened as an SST. The Range Delete count (num_range_deletions) comes from TableProperties, and the root or list head comes from the file header; the two must be "both present or both absent." Only when this count is greater than zero does the reader fetch the rep's iterator; only when the iterator is non-empty does it construct the FragmentedRangeTombstoneList. A file with no tombstones does not do this useless work. If this count also included tombstones beyond pubseq, it would be greater than zero while visible tombstones were zero, and the reader would fetch an iterator for nothing; Range Deletes are few, so counting them exactly is cheap, and there is no reason to keep the inaccuracy. The documentation line "DeleteRange is not covered" is updated to "DeleteRange is covered": the old sentence belongs to the BuildTable era, and times have changed; the words must change too.

The file journey is complete; one journey remains: how a write batch becomes a memtable.

## 6. Replay Is Missing a DeleteRange

After a crash, a prepared transaction must be rebuilt: the write batch is replayed through the transaction interface, then committed. But the transaction interface has no DeleteRange. The default implementation returns DeleteRangeCF not implemented; replay stops at this record. The point keys before the Range Delete have entered the replay batch; those after it are not reached; the record itself is absent. The upper layer propagates the error, and recovery fails. And commit is fed to the memtable from exactly this replay.

The fix is not to add a method to the transaction interface, but to write DeleteRange directly into the batch the replay wraps. Other callbacks (PutCF, DeleteCF) call txn_'s Put and Delete, and what they record is still this batch; DeleteRange has no corresponding method, so it writes this batch directly. With the fix, a prepared transaction holding a Range Delete truly completes the whole journey: prepare — crash — recover — commit.

The road now runs all the way through, but through does not mean correct.

## 7. Combinations Laid Out Along Axes

Such designs fail most easily not on the main path but in combinations. Missing one branch on any axis becomes an intermittent failure in production — a lost Range Delete, a wrong count, a wrong boundary, or even a crash. Verification is therefore laid out along axes, not along examples.

The conversion side pins the boundary first. A memtable with only one tombstone: the file must carry it; the rows it covers are also in the file, and the reader must build a tombstone list from it and hide those rows. A tombstone beyond pubseq: it is neither counted nor allowed to enlarge the file boundary. A memtable with only tombstones and no point keys: the file boundary is the tombstone's own boundary. Overlapping and duplicate tombstones are included as well — two entries with the same user key must agree in count, properties, and masking relationships.

OffsetSkipList has one more item: it now takes the conversion path, not BuildTable. The converted file must start with the pool's own header. There can be only one header; writing another before the pool would leave a second magic in the file, and the file would be one header longer than the pool. The tests compare the file header directly.

Long end keys are 66 bytes each: a two-byte prefix plus a 64-byte body. Coverage includes CSPP and OffsetSkipList, with both plain and short WAL reference formats — four configurations. The child process writes and calls `_exit` directly; when the parent reopens, conversion of the persistent memtable must happen; the end key is exclusive, the count is one, and after reopening it is still correct.

Counts that must be exact are closed here too. The same user key, a second version, one delete, and one Range Delete, across two reps, two conversion modes, and atomic flush on or off — eight combinations. The exact user-key count is then read back from the converted file header. The count is not a verbal promise; it is read out of the file.

## 8. Where Support Ends

Verification follows combinations that can be drawn; beyond those combinations there are boundaries. Three things must be stated clearly, so that "supported" is not read as "omnipotent."

**1. Crash.** crash-safe covers process crashes, not power loss; persistence semantics did not move an inch because of this design.

**2. The contract has boundaries.** The interface is responsible only for letting Range Delete live in the pool; it does not guarantee persistence on the rep's behalf. A new rep that implements a range del table must still write the root or list head into the pool header, carry the count into the file properties, and decode WAL references into end keys. This contract is written in the tests, not in the default implementation: the default implementation merely returns null.

**3. The old path is compatibility.** The old path remains, not as technical debt but as compatibility: a rep that does not implement the contract should not be forced to accept it; still less should one that accepts it but cannot do the three things — persistence, counting, decoding — be forced onto it.

## Conclusion

Whether a data structure should take the fast path should be decided by the pool, not by the write type. After Range Delete changes from an outsider into an ordinary member of the pool, storage and conversion no longer open a separate path for it; the write hint and the replayed DeleteRange are the two special cases left at the interface boundary. Whether crash-safe conversion can run has only one branch: if the rep does not accept the contract, fall back to the old path.

Where the broom does not reach, the dust will not vanish of its own accord. Exceptions must be eliminated at the root, not wiped away one site at a time downstream.

## Complaint: Upstream's Accounts

This is not design; it is old debt. In the same memtable, num_entries includes Range Delete while num_deletes does not; in the file, by upstream convention, num_deletions includes Range Delete (except ToplingZipTable, which records only num_range_deletions), and the final value of num_entries includes it too. The mismatch between names and accounting is mainly in the deletion pair: memtable's num_deletes counts only point deletes, while the file's num_deletions counts Range Deletes as well; flush copying by name loses one entry. There is an intermediate layer as well: in a few builders, TableProperties' num_entries first counts only point keys, and only at Finish adds num_range_deletions back — SimpleTopTable works this way. The final accounting is the same; the intermediate value is not.

This is historical debt left by upstream RocksDB. The names and accounting of these old fields were not designed for Range Delete; when Range Delete was added later, it could only be patched onto the old accounts. It does not cause data errors: these numbers do not participate in locating keys, and the read path does not use num_entries to find data. But inconsistent names create confusion; copy one wrong and the statistics and compaction estimates drift. num_range_deletions is the exception: it decides whether the tombstone list is built, so it must be exact.

For compatibility, ToplingDB does not change upstream's field names or final accounting; it translates once at the flush and recovery boundaries. Names unchanged, numbers corrected at the boundary — keep the mistake, but the mistake is in the name, not the number.

## Related Documents

- [MemTable Crash-Safe Recovery](Crash-Safe-Recovery)
- [LSM: SST and WAL Share Storage](CSPP-MemTable#3-memtable_as_log_index)
- [ToplingDB CSPP MemTable](CSPP-MemTable)
- [The Isomorphism Between Wait-Free Reads and Crash Safety](Wait-Free-Reads-and-Crash-Safe)
- [Crash-Safe Parallel Patricia](Crash-Safe-Parallel-Patricia)
- [Omit L0 Flush](https://github.com/topling/toplingdb/wiki/Omit-L0-Flush)
- [Easy Migration to ToplingDB: Full Functionality, Zero Code Changes](Easy-Migrate-Without-Code-Change)
- [ToplingDB Source](https://github.com/topling/toplingdb)
