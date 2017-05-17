# 目录
 - 1 前言
 - 2 测试方式
   - 2.1 硬件配置
 - 3 读性能
   - 3.1 数据远小于内存（可用内存 64 GB）
   - 3.2 数据略大于内存（可用内存 1 GB）

 # 1 前言
我们将 TerarkDB 集成到了 [Pika](https://github.com/Qihoo360/pika) 中。
 # 2 测试方式
 - 测试工具
   - [redis-benchmark](https://redis.io/topics/benchmarks) 测试工具
   - 该工具可以提供随机写入与随机读取测试

 - 测试参数（未注明的参数采用默认配置）
   - 总请求数：5000000
   - 并发客户端数：80
   - 服务端配置：
     - thread-num: 8
     - write-buffer-size: 1 GB
     - target-file-size-base: 64 MB
     - block-cache-size: 640 MB
     - allow-mmap-reads: yes

 - 测试对象
   - Qihoo360 的 [Pika](https://github.com/Qihoo360/pika)
   - Terark 的 [Pika on TerarkDB](https://github.com/Terark/pika)

  - 测试数据
    - 本测试中使用 [Amazon movie data (~ 8 million reviews)](https://snap.stanford.edu/data/web-Movies.html) 数据进行测试
  - 测试数据集尺寸
    - 约为 9.1 GB
    - 约 800 万条数据
    - 平均每条数据大约 1 KB

## 2.1 硬件配置
- Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
- Kingston 16G @ 2133 MHz x4 (64G Total)
- SanDisk SD8SBAT256G1122 (256G SSD)
- Ubuntu 16.04.2 LTS

# 3 随机读取性能
## 3.1 数据远小于内存（可用内存 64 GB）
我们在开始读性能测试之前，首先将所有数据写入数据库，然后执行压缩（compact）操作，最后开始读性能测试。

- 数据库大小比较
![数据库大小比较](https://cdn.rawgit.com/wiki/Terark/pika/image/1-Data_Storage_Size_GB.svg)

- 内存占用大小比较
![内存占用大小比较](https://cdn.rawgit.com/wiki/Terark/pika/image/1-Read_Memory_Size_GB.svg)

- 每秒查询率(QPS)性能比较

![每秒查询率(QPS)性能比较](https://cdn.rawgit.com/wiki/Terark/pika/image/1-Random_Read_QPS.svg)

- 99.9分位延迟性能比较

![99.9分位延迟性能比较](https://cdn.rawgit.com/wiki/Terark/pika/image/1-Read_Percentile_Latency_us.svg)

## 3.2 数据略大于内存（可用内存 1 GB）
