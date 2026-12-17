# 全免费自建A股数据 API 方案

> 2026-12-17 方案稿。目标：零新增费用，数据口径自控，服务自己的量化简报/虚拟盘。
>
> A fully-free, self-hosted China A-share data API plan: replace a paid third-party aggregator with free public sources (TDX quotes, Eastmoney public endpoints), self-computed market-mood / limit-up ladder metrics, SQLite storage and a small FastAPI service on home hardware. No API keys, no resale, throttled personal-research use only.

## 1. 背景与结论
- KPL 为第三方转售聚合层，3 天额度；文档路径大量臆造、部分接口 504、字段口径矛盾、历史深度浅（情绪 250 日封顶）。
- 独有且有用：情绪/连板梯队/涨停封单/板块净流入。大部分可免费替代；L2 大单、竞价委买、开盘啦题材标签免费拿不到，SOP 也不需要。
- 已缓存种子数据：情绪250日、强度100日、板块305、题材249、当日快照（本地缓存，不随仓库发布）。

## 2. 数据源（全部免费，复用现有栈）
| 数据 | 来源 | 现状 |
|---|---|---|
| 行情/K线/板块成分/财务快照 | 本地 TDX 行情服务 | 已有 |
| 涨停池/炸板/跌停/封单 | 东财公开接口（AKShare 同源端点，自写节流抓取） | 待接（盘后拉最稳） |
| 板块资金流/净流入 | 东财 push2/push2his | 已有补充层，节流≥2.5s，停于403/429 |
| 龙虎榜/游资聚合 | 东财 datacenter | 已有原始数据，聚合自算 |
| 公告/事件 | cninfo + 东财 | 已有 |
| 市场情绪/连板梯队/破板率/晋级率/赚钱效应 | 自算（TDX快照+涨停池） | 待建，口径自定并文档化 |
| 北向 | 仅成交额/十大成交/季度持股 | 已有；日净流入官方停披露，永不编造 |

合规：个人研究使用，节流、缓存、不高频轮询、不转售、不绕登录墙。

## 3. 架构（家用服务器，串行+限额，网关稳定优先）
- 采集层：复用现有东财节流抓取框架，新增 zt_pool/sector_flow/mood 计算任务；盘中低频（情绪5分钟）、盘后全量沉淀
- 存储：SQLite（本地数据盘目录），表：mood_daily、ladder_daily、zt_pool_daily、sector_flow_daily、theme_static；KPL 缓存导入为种子并标注来源
- 服务层：FastAPI 容器 astock-data-api，限额 512MB/0.5CPU，LAN 端口（如18890），接口：
  - GET /api/market/mood?date=
  - GET /api/ladder/market?date=
  - GET /api/stock/zt-pool?date=
  - GET /api/sector/ranking /api/sector/capital-flow
  - GET /api/theme/list
  - GET /api/health
- 访问：LAN + Tailscale，不暴露公网；简报脚本改调本地 API，TDX 交叉验证
- 监控：采集失败告警推送；数据新鲜度字段随接口返回

## 4. 分期
- MVP（先行）：情绪+梯队+涨停池+板块资金 4 接口、每日沉淀、种子数据导入、接进盘前/尾盘简报验证一周
- 二期：题材库近似（东财/同花顺概念）、龙虎榜营业部聚合、封单异动（东财盘口异动近似）、竞价涨幅自算
- 不做：L2、竞价委买、对外售卖/公开服务

## 5. 成本与风险
- 费用：0（现有硬件/免费源）
- 风险：东财限流/接口变更（节流+缓存+降级标注）、口径自算需回测验证、家用服务器资源（限额+串行，避开交易时段重活）
- 维护：接口变更时修抓取层，预计低频

## 6. 验收
- 接口与 KPL 缓存同日数据对照：涨跌家数/涨停数/连板高度一致或差异可解释
- 简报连续一周数据齐全、无编造、降级有标注
- 历史序列每日自动增长

## 参考文档
- [docs/KPL-API.md](docs/KPL-API.md)：第三方接口（kpl-api.cn）能力地图，含实测发现——其文档路径大量与实际不符、部分接口 504、字段口径矛盾，接入任何第三方接口前务必实测字段映射。

## 说明
- 本仓库是方案与能力地图文档，不含任何 API Key、不含缓存数据、不含个人配置。
- 数据源均为免费公开接口，个人研究使用：节流、缓存、不高频轮询、不转售、不绕登录墙。北向日净流入官方已停披露，永不编造。
- 非投资建议 / Not investment advice.
