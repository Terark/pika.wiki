# 目录
 - 1 前言
 - 2 测试方式
   - 2.1 硬件配置
 - 3 读性能

 # 1 前言
我们将 TerarkDB 集成到了 [Pika](https://github.com/Qihoo360/pika) 中。
 # 2 测试方式
 - 测试工具
   - [redis-benchmark](https://redis.io/topics/benchmarks) 测试工具
   - 该工具可以提供随机写入与随机读取测试

 - 测试参数（未注明的参数采用默认配置）
   - 服务端工作线程数：8
   - 总请求数：10000000
   - key 范围：0 - 99999999999
   - value 长度：500
   - 并发客户端数：120

 - 测试对象
   - Qihoo360 的 [Pika](https://github.com/Qihoo360/pika)
   - Terark 的 [Pika on TerarkDB](https://github.com/Terark/pika)

 - 测试内容
   - 单个 key 随机读取（GET）的每秒查询率（QPS）
   - 单个 key 随机读取（GET）的99.9分位延迟
   - 多个 key 随机读取（MGET）的每秒查询率（QPS）
   - 多个 key 随机读取（MGET）的99.9分位延迟

## 2.1 硬件配置
- Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
- Kingston 16G @ 2133 MHz x4 (64G Total)
- SanDisk SD8SBAT256G1122 (256G SSD)
- Ubuntu 16.04.2 LTS

# 3 读性能
我们在开始读性能测试之前，首先将所有数据写入数据库，然后执行压缩（compact）操作，最后开始读性能测试。

- 每秒查询率(QPS)性能比较
<img src="image/Random_Read_QPS.svg" alt="每秒查询率(QPS)性能比较" width="100%" height="100%">

- 99.9分位延迟性能比较

<img src="image/Read_Percentile_Latency_us.svg" alt="每秒查询率(QPS)性能比较" width="100%" height="100%">
