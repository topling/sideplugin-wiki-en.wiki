## [[中文版 (Chinese)]](https://github.com/topling/rockside/wiki/Compile-And-Install)

# Build and install ToplingDB
Currently, topling-rocks is a private repository that requires access. Users who do not have access to the repository will compile ToplingDB as the community version. The community edition has the same features as the enterprise edition except that it cannot create the SST of the ToplingZipTable. The community edition can also read the SST of the ToplingZipTable.
> contact at topling.cn to get ToplingDB for Enterprise

## 1. Installing dependencies
```bash
sudo yum config-manager --set-enabled powertools # Some linux distributions do not require this line
sudo yum -y epel-release centos-release-scl
sudo yum -y install git libaio-devel gcc-c++ gflags-devel zlib-devel bzip2-devel libcurl-devel liburing-devel
#sudo apt-get update -y && sudo apt-get install -y libjemalloc-dev libaio-dev libgflags-dev zlib1g-dev libbz2-dev libcurl4-gnutls-dev liburing-dev libsnappy-dev libbz2-dev liblz4-dev libzstd-dev
```
You can download one of our pre-compiled [dynamic](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-shared-community-gcc12.1-haswell-rhel8.tar.gz) or [static](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-static-community-gcc12.1-haswell-rhel8.tar.gz) libraries, or compile it yourself:

## 2. clone git
```bash
git clone https://github.com/topling/toplingdb.git
cd toplingdb
git submodule update --init --recursive
ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts # silent git
```

## 3. Dynamic library compilation, installation
```bash
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make DEBUG_LEVEL=0 install-shared
```
The default installation path is `/usr/local`, if you want to install elsewhere, specify `PREFIX=somepath`
```bash
sudo make install-shared DEBUG_LEVEL=0 PREFIX=/opt
```

### 3.1. Special notes
User programs should prefer to dynamically link to ToplingDB. [101](101)

Dynamic libraries are compiled and installed with [dcompact_worker](https://github.com/topling/topling-dcompact/blob/main/README.md) installed in `/$PREFIX/bin`.

### 3.2. DEBUG_LEVEL
DEBUG_LEVEL=? | complier| library name | link
--------------|--------:|--------------|---------
DEBUG_LEVEL=0 | release | librocksdb   | -lrocksdb
DEBUG_LEVEL=1 | Optimization debug | librocksdb_debug_1 | -lrocksdb_debug_1
DEBUG_LEVEL=2 | debug | librocksdb | -lrocksdb_debug | -lrocksdb_debug

## 4. Static library compilation and installation
```bash
make -j`nproc` DEBUG_LEVEL=0 static_lib
sudo make DEBUG_LEVEL=0 install-static
```

Static links to ToplingDB are not recommended (see [101](101)). If you must use static links, the following precautions should be taken:

### 4.1. User programs must use --whole-archive
When user programs connect to ToplingDB statically, they need to add '-Wl,--whole-archive' and '--no-whole-archive' before and after. ToplingDB's plugin mechanism is designed to isolate the direct dependency of user code on plugin code. Plugins are registered through the C++ global object construction, the code that registers plugins will be automatically deleted by the linker when statically linked, so '-Wl,--whole-archive' is needed to force the linker not to delete these codes, but at the same time, it will also cause the linker to retain the really useless code.

### 4.2. dcompact_worker is still dynamically linked
The static library is compiled and installed without dcompact_worker, because dcompact_worker relies on the ToplingDB dynamic library and loads user-defined plugins such as CompactionFilter via LD_PRELOAD. These user-defined plugins also rely on the ToplingDB dynamic library.

So, even if the application is statically linked to ToplingDB, to use distributed Compact, the corresponding CompactionFilter and other plugins of the application must be compiled into a dynamic library and loaded into dcompact_worker via LD_PRELOAD
