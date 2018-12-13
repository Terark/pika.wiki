安装 Terark Pika

1.  下载并解压 TerarkDB 核心库 :
    可在 http://terark.com/zh/engines/terarkdb 找到合适的版本，如
    ```
    wget http://terark-downloads.oss-cn-qingdao.aliyuncs.com/terarkdb/r0.99.1/terark-zip-rocksdb-Linux-x86_64-g%2B%2B-4.8-bmi2-1.tgz
    tar -zxvf terark-zip-rocksdb-Linux-x86_64-g++-4.8-bmi2-1.tgz
    ```
    0.99.1 已包含 RocksDB

2.  下载 Terark RocksDB (可选):
    ```
    git clone https://github.com/Terark/rocksdb
    git checkout next_gen
    ```

3.  下载 Terark 适配层头文件 :
    ```
    git clone https://github.com/Terark/terark-zip-rocksdb.git
    ```

4.  编译 Terark RocksDB :
    ```
    TERARK_ZIP_ROCKSDB_HOME=/path/to/terark-zip-rocksdb make static_lib -j16
    ```
    TERARK_ZIP_ROCKSDB_HOME 即 3 中下载的文件路径。

5.  将 Terark RocksDB 链接至 Pika : 
    
    在 Pika 文件夹下执行 make 时加入参数 TERARKDB_PATH 和 ROCKSDB_PATH，用以指示 1 和 2 中下载的文件夹的路径。TerarkDB 默认使用静态链接, 若希望使用动态链接则需要显示的加入参数 USE_DYNAMIC_TERARKDB=1
    例如 :

    使用静态链接 :
    ```
        export TERARKDB_PATH=/home/someone/terark-zip-rocksdb-Linux-x86_64-g++-4.8-bmi2-1 
        export ROCKSDB_PATH=/home/someone/rocksdb
        make 360=1 
    ```
    使用动态链接 :
    ```
        export TERARKDB_PATH=/home/someone/terark-zip-rocksdb-Linux-x86_64-g++-4.8-bmi2-1 
        export ROCKSDB_PATH=/home/someone/rocksdb
        make 360=1 USE_DYNAMIC_TERARKDB=1
    ```
    在编译时可以选择不定义 TERARKDB_PATH ，这样需要在启动 Pika 时使用 LD_PRELOAD 。

6.  export 如下变量：
    ```
        export TerarkZipTable_localTempDir=/terark-temp
        export TerarkZipTable_keyPrefixLen=0
        export TerarkZipTable_oldOffsetOf=0
        export TerarkZipTable_enable_partial_remove=1
        export TerarkZipTable_offsetArrayBlockUnits=128
        export TerarkZipTable_indexCacheRatio=0
        export TerarkZipTable_sampleRatio=0.02
        export TerarkZipTable_write_buffer_size=2G
        export TerarkZipTable_target_file_size_base=10G
        export TerarkZipTable_level0_file_num_compaction_trigger=5
        export TerarkZipTable_level0_slowdown_writes_trigger=30
        export TerarkZipTable_level0_stop_writes_trigger=60
        export TerarkZipTable_max_subcompactions=4
        export TerarkZipTable_warmUpIndexOnOpen=1
        export TerarkZipTable_minPreadLen=0
        export TerarkZipTable_cacheCapacityBytes=0
        export Terark_enableChecksumVerify=0
        export TerarkUseDivSufSort=0
    ```
    然后启动 Pika :
    ```
        ./output/bin/pika -c output/conf/pika.conf
    ```
    若使用动态链接，则需要 LD_LIBRARY_PATH 启动 TerarkDB
