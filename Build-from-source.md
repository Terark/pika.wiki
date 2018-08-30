## static
```
TERARK_ZIP_ROCKSDB_HOME=/path/to/terark-zip-rocksdb \
TERARKDB_PATH=/path/to/terark-zip-rocksdb/pkg/terark-zip-rocksdb-Linux-x86_64-g++-5.4-bmi2-0 \
make -j16
```

## dynamic
```
TERARK_ZIP_ROCKSDB_HOME=/path/to/terark-zip-rocksdb \
TERARKDB_PATH=/path/to/terark-zip-rocksdb/pkg/terark-zip-rocksdb-Linux-x86_64-g++-5.4-bmi2-0 \
USE_DYNAMIC_ROCKSDB=1 make -j16
```