# SLI

- SLI(`%`) = 分子/分母
- 用來衡量服務的使用情況的量化指標，類似對服務的健康狀態設定效能衡量。
- SRE 會[查看 SLI](https://cloud.google.com/blog/products/management-tools/tune-up-your-sli-metrics-cre-life-lessons) 以了解其系統是否有符合一定的服務水準。如果它低於指定的該指標過低，可能就需要其他的方式來穩定系統，例如在不同的城市運行第二個 instance 並在兩者之間運行負載平衡。如果您想知道您的服務運行的穩定度，您必須能衡量成功和不成功查詢的比率作為您的 SLI。

## error rate 

- 服務的錯誤率 
- 分母：total response count by time window
- 分子：5xx (server-side error) 數量 between `5m`, `1h`, `1d`... time window

## latency 

- 回應延遲
- 分母：total response count by time window
- 分子：超過延遲閥值的數量 => 這個 by `inline`, `offline`, `GUI` 的閥值會個別定義, e.g.
> - for `inline`, response time > 30 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`... time window
> - for `offline`, response time > 50 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`... time window
> - for `GUI`, response time > 70 ms => error++, 分別看累計的數量 between `5m`, `1h`, `1d`... time window

# SLO

- SLO 是由以下三種元素組成：SLI、一段時間區間、目標（通常以百分比呈現）
> - SLO 範例：在一個月之中，99.9% 的請求延遲有在 300ms 內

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

## sli_record (raw data)

- prodSuite, product, namespace, component, 
- labels(always 更新)
- cluster, sliName, sliValue, totalCnt, timeWindow, ts, 

## sli_view (dashboard presentation data)

- prodSuite, product, namespace, component
- labels(always 更新)
- sliName, timeWindow, ts
- fabXX ...... (sli value by fab cluster)
- totalCntByFabXX ...... (total response count by fab cluster)

## slo (SLO by component/label)

- prodSuite, product, namespace, component, label
- slo

# Loader

## Collector 

## Aggregator & Purger

- 需要 by time window 聚合 SLI 值: `5m (*12) => 1h`, `1h (*24) => 1d` ...
- 同時，因為需要在 dashboard 顯示 error budget spent => <del>所以也要統計該時間內的 error 數量</del>(不用，因為 SLI 在 DB 計算本來就有 by time window 了，所以僅需要額外紀錄 total resp count by time window 即可）
- 僅 purge 該次聚合成功的子樣本資料

### error handling in tx

- 當天 job 起來，看 DB 最新 record (key: prodSuite, product, namespace, component, timeWindow) `ts` 是否距離當前兩倍 timeWindow 以上；是的話，也重新滾一次舊資料起來 => 考慮也有 purge 動作在進行？

#### case(1)

- for `timeWindow=1h` job, 當前 `ts=2024/02/28 04:00:00`
- 抓過去 1h 的 `timeWindow=5m` 的資料 (預計要有 12 筆： `03:00:00`, `03:05:00`, `03:10:00`, `03:15:00`, `03:20:00`, `03:25:00`, `03:30:00`, `03:35:00`, `03:40:00`, `03:45:00`, `03:50:00`, `03:55:00`)
- 如果這個時候缺了一筆，這塊要撈普米資料... => 需要 collector 的 error handling 機制處理

#### case(2)

- for `timeWindow=1d` job, 當前 `ts=2024/02/28 00:00:00`
- 抓過去 1d 的 `timeWindow=1h` 的資料 (預計要有 24 筆： `2024/02/27 00:00:00`, `2024/02/27 01:00:00`, `2024/02/27 02:00:00`, `2024/02/27 03:00:00`, `2024/02/27 04:00:00`, `2024/02/27 05:00:00`, `2024/02/27 06:00:00`, `2024/02/27 07:00:00`, `2024/02/27 08:00:00`, `2024/02/27 09:00:00`, `2024/02/27 10:00:00`, `2024/02/27 11:00:00`, `2024/02/27 12:00:00`, `2024/02/27 13:00:00`, `2024/02/27 14:00:00`, `2024/02/27 15:00:00`, `2024/02/27 16:00:00`, `2024/02/27 17:00:00`, `2024/02/27 18:00:00`, `2024/02/27 19:00:00`, `2024/02/27 20:00:00`, `2024/02/27 21:00:00`, `2024/02/27 22:00:00`, `2024/02/27 23:00:00`)
- 如果這個時候缺了 2 筆 （只撈到 22 筆），這塊要迴圈進行子樣本 pre-check; 發現缺了：`2024/02/27 12:00:00`, `2024/02/27 17:00:00`
- 叫起 `timeWindow=1d` job 分別重新滾出 `2024/02/27 11:00:00 ~ 2024/02/27 11:55:00` 以及 `2024/02/27 16:00:00 ~ 2024/02/27 16:55:00` 區間的資料後
- 再進行聚合，如果聚合子樣本還是補不起來，留 log 就好，動作還是照做？？

# Reference

- [IBM Instana Observability](https://www.ibm.com/docs/zh-tw/instana-observability/current?topic=instana-service-level-objectives-slo)

