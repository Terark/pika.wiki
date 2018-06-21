## 简介

YCSB 是一个开源规范和程序套件, 用于评估计算机程序的检索和维护能力。它经常被用来比较 NoSQL 数据库管理系统的相对性能。本测试使用修改版的 YCSB 分别向官方原版 Redis、Pika 和 Redis on TerarkDB 导入 **38,508,221** 条 [wikipedia](https://dumps.wikimedia.org/backup-index.html) 文章数据，并测试在不同内存下三者的随机读性能。

YCSB 有对不同数据分布的支持，例如 `uniform`，即`均匀分布`，其测试结果主要体现的是`随机访问`的性能。本文中所有的测试均使用 `uniform` 分布。

测试程序使用 [terark/YCSB 1.0.1](https://github.com/Terark/YCSB)，我们在原版 YCSB 的基础上添加了读取文本文件作为数据源的功能。

测试的数据库有：[Redis](https://redis.io/) ，[Pika](https://github.com/Qihoo360/pika)，[Pika on TerarkDB](https://github.com/Terark/pika)

## 测试平台

<table>
  <tr>
    <th>CPU</th>
    <td>Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz x2 （共 16 核 32 线程）</td>
  </tr>
  <tr>
    <th>内存</th>
    <td>DDR4 16G @ 1866 MHz x 12 （共 <strong>192 G</strong>）</td>
  </tr>
  <tr>
    <th>SSD</th>
   <td>INTEL SSDSC2BP48 0420 <strong>IOPS 49000</strong>（共 <strong>480 G</strong>）</td>
  </tr>
  <tr>
    <th>操作系统</th>
    <td>CentOS 7</td>
  </tr>
</table>

测试中使用的官方原版 Redis 版本为 redis-4.0.9

下文 G, GB 指 2<sup>30</sup>，而非 10<sup>9</sup>。

## 数据导入

YCSB 原版只能导入**自动生成**的数据，这样的数据无法体现压缩算法的优劣，所以我们修改了 YCSB 源码，以支持**导入指定文件**中的数据。

数据导入后，数据库尺寸大小比较如下：
<table>
<tr>
  <th colspan="2" align="right">数据库尺寸</th>
  <th>压缩率</th>
  <th rowspan="4"></th>
  <th>数据条数</th>
  <th>数据大小</td>
</tr>
<tr>
  <td align="right">Redis</td>
  <td align="right">65 G</td>
  <td align="right">63.1% 或 1.58倍</td>
  <td align="center" rowspan="3">38,508,221</td>
  <td align="center" rowspan="3">103 G</td>
</tr>
<tr>
  <td align="right">Pika</td>
  <td align="right">61 G</td>
  <td align="right">59.2% 或 1.69倍</td>
</tr>
<tr>
  <td align="right">Pika on TerarkDB</td>
  <td align="right">28 G</td>
  <td align="right">27.2% 或 3.68倍</td>
</tr>
</table>

导入数据所使用的 YCSB 命令如下：

```
bin/ycsb load redis -s -P wikipedia_load.conf -threads 32
```

随机读取所使用的 YCSB 命令如下：

```
bin/ycsb run redis -s -P wikipedia_read.conf -threads 32
```

## 测试结果

我们进行了**随机读**测试，测试分别在 192G、32G、24G、8G 的内存限制下运行。不同的内存限制使用内存挤占工具实现，内存挤占工具挤占一定数量的内存（不可换出）确保数据库所能使用的内存为以上指定值。

<table>
  <tr>
    <th>内存</th><th>数据库</th><th>OPS</th>
  </tr>
  <tr align="right">
    <td rowspan="3">192G</td> 
    <td align="left">Pika on TerarkDB</td> 
    <td>94,251</td> 
  </tr>
  <tr align="right">
    <td align="left">Pika</td> 
    <td>68,638</td>
  </tr>
  <tr align="right">
    <td align="left">Redis</td>
    <td>50,132</td>
  </tr>
  <tr align="right">
    <td rowspan="3">32G</td>
    <td align="left">Pika on TerarkDB</td>
    <td>72,768</td>
  </tr>
  <tr align="right">
    <td align="left">Pika</td>
    <td>37,445</td>
  </tr>
  <tr align="right">
    <td align="left">Redis</td>
    <td>19,790</td>
  </tr>
  <tr align="right">
    <td rowspan="3">24G</td>
    <td align="left">Pika on TerarkDB</td>
    <td>47,664</td>
  </tr>
  <tr align="right">
    <td align="left">Pika</td>
    <td>30,673</td>
  </tr>
  <tr align="right">
    <td align="left">Redis</td>
    <td>13,982</td>
  </tr>
  <tr align="right">
    <td rowspan="3">8G</td>
    <td align="left">Pika on TerarkDB</td>
    <td>483</td>
  </tr>
  <tr align="right">
    <td align="left">Pika</td>
    <td>9,148</td>
  </tr>
  <tr align="right">
    <td align="left">Redis</td>
    <td></td>
  </tr>
</table>

### 配置文件

wikipedia_load.conf

```
recordcount=38508221

workload=com.yahoo.ycsb.workloads.FileWorkload

redis.host=127.0.0.1
redis.port=9221
table=data

datafile=/path/to/wikipedia.txt
fieldnames=cur_id,cur_namespace,cur_title,cur_text,cur_comment,cur_user,cur_user_text,cur_timestamp,cur_restrictions,cur_counter,cur_is_redirect,cur_minor_edit,cur_random,cur_touched,inverse_timestamp
delimiter=\t
usecustomkey=true
keyfield=0,1,2
fieldnum=15
```

wikipedia_read.conf

```
operationcount=38508221
workload=com.yahoo.ycsb.workloads.FileWorkload

readallfields=true
sourcefromself=false

readproportion=1
writeproportion=0

redis.host=127.0.0.1
redis.port=9221
table=data
requestdistribution=uniform

keyfile=/disk2/data/wikipedia.flat.no.tab.key.shuf
datafile=/disk2/data/wikipedia.flat.no.tab

fieldnames=cur_id,cur_namespace,cur_title,cur_text,cur_comment,cur_user,cur_user_text,cur_timestamp,cur_restrictions,cur_counter,cur_is_redirect,cur_minor_edit,cur_random,cur_touched,inverse_timestamp
delimiter=\t
usecustomkey=true
keyfield=0,1,2
fieldnum=15

writeinread=false
writerate=0
batchread=1
```

[配置文件说明](https://github.com/Terark/YCSB/blob/master/README-terark.md)