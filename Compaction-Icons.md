## Introduction
To express Compaction types(reasons) accurately and intuitively, compacting SST files are shown with different icons.

## Files are not being compacted
When SST files are not being compacted, there is no highlight background colors.

&#128161;|Files marked for need compact
:-------:|----------------
&#128309;|Normal Files

## Files being compacted
When files are being compacted, their background will be colored, different color for different compaction jobs, while file icons expressing different compact types(reasons).

Icon| Compact type(reason)<br>(Reason trigger compact)|Description
:-------:|----------------|-----------------
&#128994;|Reach max level size|Or reach max L0 file number
&#128400;|Manual compaction|
&#128161;|Marked for compact|Current file was marked
&#11088; |Marked for compact|Other file(s) was marked
&#128314;|Bottom compaction|Same as bottom-most files
|<hr>|**Below are not normal**|**Below are not normal**
&#127757;|Universal Compaction|
&#128644;|FIFO Compact|Train head
&#9201;  |TTL trigger|
&#9202;  |Periodic compaction|
&#128293;|Change Temperature|Flame express temperature
&#128686;|Force Blob GC|
&#128257;|RoundRobin TTL|

Bottom-most level SST files has an extra icon(&#128314;), in the above table, icons(emoj) take effect for whole CompactionJob(s), if there is a SST file is belong to the bottom-most level, this file will has two icons, except the icon in the above table, add the extra icon(&#128314;)

The meanings of "bottom-most" includes two cases:
1. The SST file is belong to the bottom-most level
2. There is no bottom level files covered by Key range of the SST file
## Sample screen shot
Different highlight background express different compaction jobs.
![alt text](image/lsm-sst-list-en.png)
