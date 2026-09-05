### [[中文版 (Chinese)]](https://github.com/topling/rockside/wiki/Topling-Partner)

# Topling Partner

## 1. Access to private component source

For the enterprise edition and access to private component source, contact [Topling](https://topling.cn) (contact (at) topling.cn) with your GitHub account. Topling will confirm access to the relevant repositories.

To access an authorized repository over SSH, configure an SSH public key in your GitHub account. The current Makefile defaults to `git@github.com:rockeet/topling-rocks` for `topling-rocks`, but uses HTTPS for `cspp-memtable`; not all component repositories use SSH.

## 2. Get and compile ToplingDB

See [Compile and Install](Compile-And-Install) and the [ToplingDB Quick Start](https://github.com/topling/toplingdb#quick-start).

The current build enables `WITH_TOPLING_ROCKS=1` and `WITH_CSPP_MEMTABLE=1` by default. When the corresponding private source is unavailable, the Makefile also provides rules to download precompiled trial objects:

- ToplingZipTable Builder: `top_zip_table_builder.o`.
- CSPP MemTable: `cspp_memtable.o`.

Lack of private repository access therefore does not necessarily mean that these components are absent from the build. Nor can the difference between community and enterprise builds be reduced to “cannot create ToplingZipTable SST files.” The trial objects must be available for download and match the build configuration.

To explicitly disable both components, pass these arguments to both the build and installation commands:

```bash
WITH_TOPLING_ROCKS=0 WITH_CSPP_MEMTABLE=0
```

These are `make` arguments, not a standalone command. Disabling Topling Rocks requires disabling CSPP MemTable as well. Conversely, CSPP MemTable can be disabled while keeping Topling Rocks enabled.

## 3. Related components

| Repository | Purpose |
|---|---|
| [topling-rocks](https://github.com/rockeet/topling-rocks) | Private [ToplingZipTable](ToplingZipTable) Builder implementation |
| [cspp-memtable](https://github.com/topling/cspp-memtable) | Private [CSPP MemTable](ToplingCSPPMemTab) implementation |
| [topling-zip_table_reader](https://github.com/topling/topling-zip_table_reader) | Open-source ToplingZipTable Reader |

The Reader can read existing ToplingZipTable SST files. Creating SST files in this format requires linking the Builder implementation, either built from private source or supplied as a precompiled trial object.

ToplingZipTable is normally configured inside DispatcherTable. Without a linked Builder, ToplingZipTableFactory's `NewTableBuilder` returns a null pointer, and DispatcherTable uses the configured `default` TableFactory instead. That default factory must support creating SST files.

These build rules are implemented in ToplingDB's [Makefile](https://github.com/topling/toplingdb/blob/memtable_as_log_index/Makefile). Contact Topling for source access and enterprise usage.
