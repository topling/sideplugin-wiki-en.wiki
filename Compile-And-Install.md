## [[中文版 (Chinese)]](https://github.com/topling/rockside/wiki/Compile-And-Install)

# Build and install ToplingDB
The Makefile retrieves component source and enables ToplingZipTable Builder and CSPP MemTable by default. If the corresponding private source is unavailable, it also provides rules to download precompiled trial objects. The open-source Reader can read ToplingZipTable SST files; creating them requires a Builder. See [Topling Partner](Topling-Partner) for source access, trial objects and build switches.

> Contact contact (at) topling.cn for ToplingDB Enterprise.

## 1. Installing dependencies
```bash
sudo yum config-manager --set-enabled powertools # Some linux distributions do not require this line
sudo yum -y install epel-release centos-release-scl
sudo yum -y install git libaio-devel gcc-c++ gflags-devel zlib-devel bzip2-devel libcurl-devel liburing-devel
#sudo apt-get update -y && sudo apt-get install -y libjemalloc-dev libaio-dev libgflags-dev zlib1g-dev libbz2-dev libcurl4-gnutls-dev liburing-dev libsnappy-dev libbz2-dev liblz4-dev libzstd-dev
```
You can download one of our pre-compiled [dynamic](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-shared-community-gcc12.1-haswell-rhel8.tar.gz) or [static](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-static-community-gcc12.1-haswell-rhel8.tar.gz) libraries, or compile it yourself:

## 2. clone git
```bash
git clone https://github.com/topling/toplingdb.git
cd toplingdb
git submodule update --init --recursive
```

## 3. Dynamic library compilation, installation
```bash
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make DEBUG_LEVEL=0 UPDATE_REPO=0 install-dev-shared
```
The default installation path is `/usr/local`, if you want to install elsewhere, specify `PREFIX=somepath`
```bash
sudo make install-dev-shared DEBUG_LEVEL=0 UPDATE_REPO=0 PREFIX=/opt
```

### 3.1. Special notes
User programs should prefer to dynamically link to ToplingDB. [101](101)

The `install-dev-shared` target installs the shared library, development headers, pkg-config metadata, Web assets and configuration template. The `install-shared` target installs only the shared library and version symlinks. Neither target installs [dcompact_worker](https://github.com/topling/topling-dcompact/blob/main/README.md). To install the worker, also run:

```bash
sudo make install-dcompact DEBUG_LEVEL=0 UPDATE_REPO=0 PREFIX=/opt
```

This installs `dcompact_worker.exe` under `/opt/bin`. Use the same component switches and `DEBUG_LEVEL` for building and installing. `UPDATE_REPO=0` skips automatic pulls of existing component checkouts; missing components can still trigger clones or downloads.

Current source builds incorporate the Topling core object files directly into `librocksdb`; separate `libterark-*.so` libraries do not need to be loaded. If you install under `/opt` and `/opt/lib` is not already in the dynamic linker's search path, you can set:

```bash
export LD_LIBRARY_PATH="/opt/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

For older versions or precompiled releases, use the dependencies and directory layout of that version rather than assuming the same dependencies as a current source build.

### 3.2. DEBUG_LEVEL
DEBUG_LEVEL=? | complier| library name | link
--------------|--------:|--------------|---------
DEBUG_LEVEL=0 | release | librocksdb   | -lrocksdb
DEBUG_LEVEL=1 | Optimization debug | librocksdb_debug_1 | -lrocksdb_debug_1
DEBUG_LEVEL=2 | debug | librocksdb_debug | -lrocksdb_debug

## 4. Static library compilation and installation
```bash
make -j`nproc` DEBUG_LEVEL=0 static_lib
sudo make DEBUG_LEVEL=0 UPDATE_REPO=0 install-dev-static
```

Static links to ToplingDB are not recommended (see [101](101)). If you must use static links, the following precautions should be taken:

### 4.1. User programs must use --whole-archive
When user programs connect to ToplingDB statically, they need to add '-Wl,--whole-archive' and '--no-whole-archive' before and after. ToplingDB's plugin mechanism is designed to isolate the direct dependency of user code on plugin code. Plugins are registered through the C++ global object construction, the code that registers plugins will be automatically deleted by the linker when statically linked, so '-Wl,--whole-archive' is needed to force the linker not to delete these codes, but at the same time, it will also cause the linker to retain the really useless code.

### 4.2. dcompact_worker is still dynamically linked
The static library is compiled and installed without dcompact_worker, because dcompact_worker relies on the ToplingDB dynamic library and loads user-defined plugins such as CompactionFilter via LD_PRELOAD. These user-defined plugins also rely on the ToplingDB dynamic library.

So, even if the application is statically linked to ToplingDB, to use distributed Compact, the corresponding CompactionFilter and other plugins of the application must be compiled into a dynamic library and loaded into dcompact_worker via LD_PRELOAD
