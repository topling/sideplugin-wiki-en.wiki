### [[中文版 (Chinese)]](https://github.com/topling/rockside/wiki/Topling-Partner)

# Topling Partner

## 1. Get access to topling's private repository

Contact [topling](https://topling.cn) (contact (at) topling.cn) and tell us your github account number, we will add you to our github repository, so that you have access to topling github **private repository**.

You need to add the public key (~/.ssh/id_rsa.pub) to your github account, so that you can directly clone topling github's **private repository** without a password.

[ToplingDB](https://github.com/topling/toplingdb) will automatically clone topling github's private repository in the Makefile (it uses the git@ protocol, so as long as you have access rights, adding the public key to your github account is the most convenient way).

## 2. Get & compile ToplingDB

Most private repositories are automatically cloned through ToplingDB's Makefile, so corresponding access permissions are required. If there is no permission, the automatic clone will fail, and the module will be ignored. ToplingDB will still compile successfully, but the compiled product (librocksdb.so) will not Contains the corresponding components. ——This is also a unique advantage of the SidePlugin system.

Refer to [Steps of compiling and running ToplingDB db_bench](https://github.com/topling/toplingdb#run-db_bench).

# 3. Private repository currently open to Partners

github repository | wiki documentation
------------|---------------
[topling-rocks](https://github.com/topling/rockside/wiki/ToplingZipTable)|[[ToplingZipTable]], Now [ToplingZipTableReader](https://github.com/topling/topling-zip_table_reader) is open source, <br>ToplingZipTableBuilder is not open source]