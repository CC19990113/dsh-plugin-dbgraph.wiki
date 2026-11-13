[English](Home) · **中文**

# dbgraph

把数据库结构提前喂给 agent，让它 **一次调用就出答案，而不是五次**。

这是一个 DSH 插件：把远端库的 **catalog**（每张表、每个字段、注释、键、索引，以及有限的枚举值采样）索引到本地 SQLite（`~/.dsh/dbgraph`），并把摘要注入系统提示。模型读这份索引，而不是花来回回合去 `SHOW TABLES` / `DESCRIBE`；真正的取数只发一次查询。

```sh
dsh plugin --profile web add dsh-plugin-dbgraph
```

## 为什么

没有索引时，回答「张三的密码是什么」是这样的：`SHOW TABLES` → `DESCRIBE sys_user` → 猜错 `WHERE status = 1` → 改成 `'paid'` → 2000 行进 transcript。**四个模型回合、四个网络来回、两次猜错。**

**贵的是模型的回合，不是数据库。** 一个回合几秒钟，而一次查询只要 100 毫秒。

## 八个操作

| 操作 | 回答 |
|---|---|
| `connections` | 已配置连接及其索引状态 |
| `schema` | 某连接的结构总览 |
| `objects` | 按词找表，带排名 |
| `columns` | 某张表的字段 |
| `find` | 词 → 表与字段（**离线**），然后执行一次参数化查询 |
| `sql` | 一条语句，或一次最多 **6 条**批量 |
| `impact` | 改这张表会波及什么 |
| `refs` | 谁引用这张表 |

`find` 是快路径。`where` 支持九个操作符 —— `eq, ne, gt, gte, lt, lte, in, like, is_null` —— 全部参数化、闭集白名单，外加最多三个 `order` 项。批量 `sql` 按序执行：某条失败不影响其余，没跑的条目回 `skipped: <reason>` 而不是服务端错误。

## 结构在本地，数据在线上

| | 放在哪 | 为什么 |
|---|---|---|
| 表、字段、注释、键、索引、枚举采样、行数估算 | **本地索引** | 零网络、可离线、问「这列什么意思」不需要凭据 |
| 真正的行值 | **永远走线上** | 缓存下来的密码不是快，是错 |

两级：**L1**（名字与类型，秒级可用）与 **L2**（注释、键、索引、行数估算、枚举采样）。L2 失败不会丢掉已经拿到的结构快照。

## 实测性能

对生产 Doris 数仓（只读账号，单分区 2926 万行）：

| | 耗时 |
|---|---|
| 本地解析 + SQLite | 0.3 ms |
| 纯网络来回（`SELECT 1`，连接池已热） | 32 ms |
| `find` 指定 3 列 | 35 ms |
| `find` 读全部 27 列 | 126–902 ms |
| 单分区 `count(*)` | 1039 ms |

插件自己的开销可以忽略；真正花时间的是**列宽**和**聚合**。所以：读了宽表（≥10 列）全部列的 `find` 会在回答里说明并附实测倍数；每次会话对每个连接跑一次 `SELECT 1` 预热，把建池那约 110 毫秒从你的第一个问题里挪走。

索引写入跑在 Rust 内核里（napi `AsyncTask`）：500 表 / 10000 列 **218 ms**，JavaScript 写入器要 1992 ms —— 主线程阻塞下降 59 倍。JS 写入器保留为一致性参照与回退路径。

## 敏感列遮蔽

`password`、`passwd`、`pwd`、`secret`、`token`、`salt`、`id_card` 等列默认返回 `[REDACTED]`。凭据不落在 `connections.json`：连接只存一个**引用**，每次操作时经宿主的 `ctx.credentials` 解析。

## 给人的入口

- `/dbgraph status | index | connections | add | remove` —— 不花模型回合
- 系统提示里的摘要会列出所有已索引的表，模型不用问就知道有哪些

## 链接

- [GitHub](https://github.com/CC19990113/dsh-plugin-dbgraph)
- [npm](https://www.npmjs.com/package/dsh-plugin-dbgraph)
- [README](https://github.com/CC19990113/dsh-plugin-dbgraph#readme)
