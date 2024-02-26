# SLI

- error rate 服務的錯誤率 5xx (server-side error)
- latency 回應延遲

# SLO

- 範例中的 SLI 基於**延遲**度量值的第 90th 個百分位數，以及臨界值 2 秒。 
- 錯誤預算是 1 減去 SLO 的目標值乘以時間範圍。 對於小組件上所顯示 7 天的顯示時間範圍，它會轉換為 504 分鐘的錯誤預算: `504 minutes = (1 - 95%) * 10080 minutes`
- 範例 SLO 在選取的時間範圍中違規，因為花費的錯誤預算 565 分鐘超出該限制。


![](https://www.ibm.com/docs/zh-tw/SSE1JP5_current/src/pages/service_level_objectives/assets/slo_widget.png)

----

# Dashbord

- Grafana
- User can select time window (`tir`): `5m`, `1h`, `1d`, `1M`, `1y`
- 根據 time window 顯示 current state(e.g. 93.99%) v.s. target(e.g. 95%) 以及 error budget spent(e.g. 565m) v.s. error budget(e.g. 504m)
> - 所以 DB 只需要紀錄 SLO 目標值，然後 dashboard 再根據 time window 撈出 DB 紀錄的 error budget spent

# DB

- MariaDB => single datasource for Grafana with `MySQL` datasource
- Tables: 
> - `sli_record`
> - `sli_view`
> - `components_slo` by time window

# Aggregator

- 需要 by time window 聚合 SLI 值: `5m (*12) => 1h`, `1h (*24) => 1d` ...
- 同時，因為需要在 dashboard 顯示 error budget spent => 所以也要統計該時間內的 error 數量
> - 5xx 數量 between `5m`, `1h`, `1d`...
> - 超過延遲閥值的數量 => 這個 by `inline`, `offline`, `GUI` 的閥值會個別定義, e.g.
> - for `inline`, 該 resp time > 30 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`...
> - for `offline`, 該 resp time > 50 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`...
> - for `GUI`, 該 resp time > 70 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`...

# Reference

- [IBM Instana Observability](https://www.ibm.com/docs/zh-tw/instana-observability/current?topic=instana-service-level-objectives-slo)

