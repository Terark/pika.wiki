# 目录
 - 1 前言
 - 2 测试方式
   - 2.1 硬件配置
 - 3 读性能
   - 3.1 数据远小于内存（可用内存 192 GB）
   - 3.2 数据远大于内存（可用内存 2 GB）
   - 3.3 数据远大于内存（可用内存 1 GB）

 # 1 前言
我们将 TerarkDB 集成到了 [Pika](https://github.com/Terark/pika) 中。
 # 2 测试方式
 - 测试工具
   - [redis-benchmark](https://github.com/Terark/terarkdb-ssdb-test/tree/v01.redis) 测试工具
   - 该工具可以提供随机写入与随机读取测试

 - 测试参数（未注明的参数采用默认配置）
   - 总请求数：15000000
   - 线程数：30
   - 统一使用 mget, size 为50
   - 数据库配置：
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
- CPU: Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz x2 (16 core, 32 threads total)
- RAM: DDR4 1866 MHz (192G total)
- SSD: INTEL 730 IOPS 89000
- CentOS Linux release 7.3.1611 (Core)

# 3 随机读取性能
我们在开始读性能测试之前，首先将所有数据写入数据库，然后执行压缩（compact）操作，最后开始读性能测试。
经过压缩后，原生 pika 占用内存4.3G, Pika on TerarkDb 占用内存 2.2G.
- 内存受限情况通过修改 Linux 内核参数直接限制系统可用内存来达到限制总内存开销的目的
- 得益于 TerarkZipTable 的压缩算法，Pika on TerarkDB 的数据库尺寸远小于原版 Pika

## 3.1 数据远小于内存（可用内存 192 GB）

- 每秒查询率(QPS)性能比较
  - 原生 pika: 324,835
  - Pika on Terark: 407,720

- 得益于 TerarkZipTable 采用的可检索压缩技术，使得 Pika on TerarkDB 的随机访问性能得到极大提升

## 3.2 数据大于内存（可用内存 2 GB）

- 每秒查询率(QPS)性能比较
  - 原生 pika: 14,183
  - Pika on Terark: 236,837

- 由于 Pika on TerarkDB 占用内存小，在内存受限的情况下依然可以表现出大部分性能，而原版 Pika 则极大地受到内存限制，发挥不出性能

## 3.3 数据远大于内存（可用内存 1 GB）

- 每秒查询率(QPS)性能比较
  - 原生 pika: 8,362
  - Pika on Terark: 68,808

- 进一步限制内存后 Pika on TerarkDB 也受制于有限的内存资源而发挥不了全部性能。但由于它本身比原版 Pika 需要的内存资源少，因此表现出来的性能依然更加优秀