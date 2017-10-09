
以下列出的是[阿里云 redis](https://help.aliyun.com/document_detail/26356.html?spm=5176.doc35371.6.562.phmkoG) 支持但 [pika](https://github.com/Qihoo360/pika/wiki/pika-%E6%94%AF%E6%8C%81%E7%9A%84redis%E6%8E%A5%E5%8F%A3%E5%8F%8A%E5%85%BC%E5%AE%B9%E6%83%85%E5%86%B5) 尚未支持的接口。数量大约为50个左右。

### keys

未提供任何支持
(del, dump, exists, expire, move, persist, scan, sort, ttl, ...)


### string

bitop, bitpos, getbit, setbit: 与redis不同，pika的bit操作范围为2^18

(bitcount, msetnx, psetex) 未支持


### hash

都支持

### list

(blpop, brpop, brpoplpush) 未支持

### set

srandmember：pika 介绍提示 时间复杂度O( n )，耗时较多

### ordered set

zscore：目前支持的数据范围是[-10^13, 10^13]。精度支持10e-5(小数点后5位)，小于Redis的数据范围；

### hyperloglog

都支持

### geo

都支持

### pub/sub

未提供任何支持 (publish, pubsub, subscribe, ...)

### transaction

未提供任何支持 (exec, multi, watch, ...)

### connection

(auth, echo, select) 未支持

### server

除 config 外，未提供任何支持 (flushall, flushdb, dbsize, keys, ...)


### scripting

未提供任何支持 (eval, scriptload, scriptkill)