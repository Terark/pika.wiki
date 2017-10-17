
以下是初步划分的 Ardb 功能子模块，将通过阅读代码、运行 UT 等方式进行正确性验证。

稳定性验证初步考虑使用 terarkdb-ssdb-test 多线程插入数据来进行验证。

| 功能模块 | 时间预估 | 验证进度 | 备注 |
|:---------:|-------|---------|-----|
| string | N days | TBD | |
| hash   | N days | TBD | |
| set    | N days | TBD | |
| zset   | N days | TBD | |
| list   | N days | TBD | |
| keys   | N days | TBD | |
| ttl    | N days | TBD | |
| transaction | N days | TBD | |
| scripting | N days | TBD | |
| pub/sub | N days | TBD | |
| task dispatch | N days | TBD |  |
| command parse | N days | TBD |  |
| others | N days | TBD | |
| cluster | | WNS(won't support) | 暂时不确定用户是否需要该功能 |
| master/slave | | WNS | 暂时不确定用户是否需要该功能 |
| 各接口返回值 | N days | TBD | |
| 稳定性 | 年后继续 | TBD | |