# 开盘啦 API（kpl-api.cn）能力地图

> 参考文档：第三方接口能力地图。实测发现其文档与实际多有不符——文档路径大量臆造、部分接口 504、字段口径矛盾、历史深度浅（情绪 250 日封顶）。以下为文档通读整理，接入前必须实测。

> 2026-12-17 只读通读 https://kpl-api.cn/docs.html 整理。未调用鉴权接口，未记录任何密钥。

## 全局
- Base: https://kpl-api.cn，全部 GET，路径 /api/...，鉴权 Header `X-API-Key`
- 共 536 接口，7 大分组：行情144 / 短线情绪与涨停159 / 资金与主力55（标 LV2）；板块题材82 / 基本面资讯46 / 多资产26 / 系统工具24（标标准）
- 实时 358、历史 27（其余未标注）
- 文档未给：价格套餐、LV2 与标准权限差、QPS/日配额、错误码、历史深度、更新频率
- 响应多为位置型二维数组，字段含义文档未逐项定义；参数表类型列不可靠。接入时必须实测字段映射，不能只靠文档。

## 对 SOP 最有价值的接口
- 市场层：/api/market/mood（涨跌家数/涨停跌停炸板/封板率/最高连板/情绪分/成交额/北向）、/market/breadth、/market/amount
- 板块层：/api/sector/ranking、/sector/capital-flow、/sector/duration（持续性）、/sector/leader、/sector/constituents、/theme/hot、/theme/duration
- 情绪/梯队：/api/stock/zt-pool、/stock/lianban-ladder、/market/promote-rate、/market/zb-rate
- 资金：/api/capital/sector-flow、/capital/stock-flow、/capital/northbound、/lhb/list
- 行情：/api/stock/kline、/stock/intraday、/stock/vwap、/auction/*（集合竞价）

## 代表接口参数（抽样）
- GET /api/sector/ranking: date/type/order/page_size/page 均非必填
- GET /api/stock/kline: code 必填，period/count/fq 非必填
- GET /api/market/mood: date 非必填；返回 up/down/zt/dt/zb/seal_rate/max_lianban/mood_score/total_amount/north_money 等
- GET /api/stock/zt-pool: order/page_size/page 非必填；返回位置型 list

## 接入注意
- 先用 /api/system/quota、/api/system/rate-limit 查配额，再定调用频率
- 位置型数组逐接口实测映射并落盘记录
- 北向资金字段需核实口径（官方日净流入 2024-08 后停披露，谨防旧口径/估算值）
- 密钥走安全录入，不进代码仓库/记忆/日志
