# ctx search ≤5s 提速方案(b 面:服务端 DDL)

状态:方案文档(2026-12-03)。所有数字均为 tmp_tok_probe 沙盒实测,生产表未动。
预算红线:search ≤5s。当前:1d 全扫 ~9s(max_threads=8 后)。

## 已实测的事实基座

| 事实 | 实测来源 |
|---|---|
| 一列至多一个 text 索引 | `CREATE TABLE ... INDEX ×2` 报 "Column payload must not have more than one text index" |
| hasToken/hasPhrase 咬 text(splitByNonAlpha);mSA/unicodeWord/posCI 不咬 | EXPLAIN indexes=1 双表沙盒 |
| 常见词在任何 tokenizer 下剪枝饱和(error: 310→306 granules) | 同上 |
| mSA 咬 text(ngrams(N));词长<N 退化 | EXPLAIN |
| 服务器 26.8.9 解析器 17 个,含 splitByRegexp/splitByString/sparseGrams/unicodeWord | system.tokenizers |
| 头 1KB 召回 81.6%,2KB 82.6%(全列召回的天花板) | uniqExact 召回探针 |
| 瓶颈 = ZSTD 解压 + mSA 求值,~1GiB/s(8 线程) | query_log read_bytes/duration |

## 方案 A(推荐):物化头列 + 双速查询

```sql
-- 1. 加头列(物化,新写入即时生效)
ALTER TABLE llm.gateway_log
  ADD COLUMN payload_head String MATERIALIZED substringUTF8(payload, 1, 1024)
  CODEC(ZSTD(3));

-- 2. 回填存量(278 万行,分钟级;按需断点续跑)
ALTER TABLE llm.gateway_log
  MATERIALIZE COLUMN payload_head SETTINGS mutations_sync = 0;
```

CLI 侧改为:第一段聚合先扫 `payload_head`(~500GiB→2GiB 级,亚秒);`--deep` 旗标或
`hits` 稀疏时回退全列(保召回,用户知情)。预期:快道 <1s,深道 = 现 ~9s。
代价:盘 +~2GiB、写放大微增。**取舍:默认快道 81.6% 召回,召回敏感场景走 --deep。**

## 方案 A'(变体):索引面同步换词法

若采纳 A,可同时评估:

```sql
-- 正则分词示例(自定义分隔符面;一列一索引,替换需 DROP INDEX idx_text)
ALTER TABLE llm.gateway_log DROP INDEX idx_text;
ALTER TABLE llm.gateway_log ADD INDEX idx_text payload
  TYPE text(tokenizer = splitByRegexp('[\s,;:()\[\]{}"'']+')) GRANULARITY 4;
```

词法换 hasToken 系咬合。**注意:换 tokenizer 后现码 mSA 不再咬索引(实测),必须
连 CLI 词法一起换;且常见词剪枝仍饱和,收益集中在稀有词。** 故此项仅作 A 的补充,
不单独成立。

## 方案 B(不推荐):ngrambf / 词级 tokenizer 重索引

- ngrambf_v1(3,2M,3,0):对 mSA 零咬合(实测),换 hasToken 后常见词仍零剪枝。
- text(splitByNonAlpha):CJK 连写不成词,「证书」等词搜索全废;unicodeWord 逐字分词
  在 CJK 上反而精确,但实测索引咬合面(hasToken 不咬 unicodeWord)不符。

## 方案 C(独立项):CODEC 换 LZ4

```sql
-- 解压吞吐 ↑(估 1.5-2×),盘占用 ↑(ZSTD 3:1 vs LZ4 ~2:1,全表 13GB→~20GB)
ALTER TABLE llm.gateway_log MODIFY COLUMN payload CODEC(LZ4);
```

实测数字待补(沙盒基准跑中)。若 LZ4 全扫 3d 进 5s,可与 A 组合:A 快道亚秒 +
LZ4 深道 ≤5s,召回无损。**此项不改语义,纯提速,风险最低。**

## 决策建议

A(头列双速)为主,C(LZ4)视实测决定是否叠加;B 否决。所有 ALTER 由用户裁定执行,
本文档不给自动执行面。
