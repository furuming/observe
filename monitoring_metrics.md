# 監視指標定義書

## 1. 目的・対象構成

Prometheus、Loki、cAdvisor、Grafanaを用いたDocker環境の統合監視を想定する。

| コンポーネント | 役割 |
|---|---|
| Prometheus | メトリクス収集・蓄積・集計・ルール評価 |
| Loki | ログ蓄積・検索・集計 |
| cAdvisor | コンテナのリソース情報収集 |
| Grafana | 可視化・探索・アラート管理 |
| BugSink（将来連携） | 例外収集・Issue管理 |

### 監視優先度

- **A：必須** — 日常監視・障害検知
- **B：推奨** — 性能劣化・障害予兆の把握
- **C：詳細** — トラブルシューティング

## 2. cAdvisor：コンテナ監視

### 2.1 CPU

| 優先度 | 日本語表示名 | メトリクス・算出方法 | 表示単位 |
|---|---|---|---|
| A | CPU使用量 | `rate(container_cpu_usage_seconds_total[5m])` | core |
| A | CPU割当上限に対する使用率 | CPU使用量 / (quota / period) × 100 | % |
| B | CPUスロットリング率 | `rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m]) * 100` | % |
| B | CPUスロットリング時間 | `increase(container_cpu_cfs_throttled_seconds_total[1h])` | s |
| C | ユーザーCPU使用量 | `rate(container_cpu_user_seconds_total[5m])` | core |
| C | システムCPU使用量 | `rate(container_cpu_system_seconds_total[5m])` | core |
| C | CPU割当上限 | `container_spec_cpu_quota / container_spec_cpu_period` | core |

CPU上限が未設定の場合は割当上限比を算出せず、CPU使用量（core）を表示する。CPUスロットリング率の分母がゼロの場合も欠損として扱う。

### 2.2 メモリ

| 優先度 | 日本語表示名 | メトリクス・算出方法 | 表示単位 |
|---|---|---|---|
| A | メモリWorking set | `container_memory_working_set_bytes` | bytes |
| A | メモリ使用率 | Working set / 有効なメモリ上限 × 100 | % |
| A | メモリ上限 | `container_spec_memory_limit_bytes` | bytes |
| A | OOM発生回数 | `increase(container_oom_events_total[24h])` | 回 |
| B | 総メモリ使用量 | `container_memory_usage_bytes` | bytes |
| B | RSSメモリ使用量 | `container_memory_rss` | bytes |
| B | キャッシュ使用量 | `container_memory_cache` | bytes |
| B | スワップ使用量 | `container_memory_swap` | bytes |
| C | メモリ確保失敗回数 | `increase(container_memory_failcnt[24h])` | 回 |

Working setは回収困難なメモリの近似値であり、厳密な実使用量ではない。上限未設定時の値は環境依存なので使用率の計算から除外する。

### 2.3 ディスク・ストレージ

| 優先度 | 日本語表示名 | メトリクス・算出方法 | 表示単位 |
|---|---|---|---|
| A | ファイルシステム使用量 | `container_fs_usage_bytes` | bytes |
| A | ファイルシステム使用率 | `container_fs_usage_bytes / container_fs_limit_bytes * 100` | % |
| B | ファイルシステム容量 | `container_fs_limit_bytes` | bytes |
| B | ディスク読み込み速度 | `rate(container_fs_reads_bytes_total[5m])` | B/s |
| B | ディスク書き込み速度 | `rate(container_fs_writes_bytes_total[5m])` | B/s |
| B | 読み込みIOPS | `rate(container_fs_reads_total[5m])` | 回/s |
| B | 書き込みIOPS | `rate(container_fs_writes_total[5m])` | 回/s |
| C | ディスクI/O処理時間 | `increase(container_fs_io_time_seconds_total[1h])` | s |

コンテナのファイルシステム容量はホストや永続ボリュームの容量を必ずしも表さない。共有デバイスの重複集計に注意する。

### 2.4 ネットワーク

| 優先度 | 日本語表示名 | メトリクス | 表示単位 |
|---|---|---|---|
| A | ネットワーク受信速度 | `container_network_receive_bytes_total` | B/s（rate） |
| A | ネットワーク送信速度 | `container_network_transmit_bytes_total` | B/s（rate） |
| B | 受信エラー数 | `container_network_receive_errors_total` | 件（increase） |
| B | 送信エラー数 | `container_network_transmit_errors_total` | 件（increase） |
| B | 受信パケット破棄数 | `container_network_receive_packets_dropped_total` | 件（increase） |
| B | 送信パケット破棄数 | `container_network_transmit_packets_dropped_total` | 件（increase） |
| C | 受信パケット数 | `container_network_receive_packets_total` | 件（increase） |
| C | 送信パケット数 | `container_network_transmit_packets_total` | 件（increase） |

### 2.5 コンテナ稼働状況

| 優先度 | 日本語表示名 | メトリクス・算出方法 |
|---|---|---|
| A | 観測中のコンテナ数 | `container_last_seen` を対象コンテナに絞り集計 |
| A | コンテナ稼働時間 | `time() - container_start_time_seconds` |
| A | 最終観測からの経過時間 | `time() - container_last_seen` |
| B | プロセス数 | `container_processes` |
| B | スレッド数 | `container_threads` |
| C | オープンファイル数 | `container_file_descriptors` |
| C | ソケット数 | `container_sockets` |

cAdvisor単体では停止済みコンテナの状態、正確な再起動回数、Healthcheckの結果を十分に把握できない。ルートcgroupや中間cgroupを除外し、実際のコンテナだけを集計する。

## 3. Prometheus：監視基盤監視

### 3.1 データ収集

| 優先度 | 日本語表示名 | メトリクス・算出方法 |
|---|---|---|
| A | 監視対象の疎通状態 | `up` |
| A | データ収集失敗対象数 | `count(up == 0) or vector(0)` |
| A | データ収集処理時間 | `scrape_duration_seconds` |
| B | 収集サンプル数 | `scrape_samples_scraped` |
| B | フィルタリング後サンプル数 | `scrape_samples_post_metric_relabeling` |
| B | 新規追加時系列数 | `scrape_series_added` |

`up` はスクレイプ成功を表すもので、サービスの正常動作を保証しない。対象の消失は別途 `absent()` 等や期待対象一覧との比較で検知する。

### 3.2 TSDB・内部処理

| 優先度 | 日本語表示名 | メトリクス |
|---|---|---|
| A | 保存ブロック容量 | `prometheus_tsdb_storage_blocks_bytes` |
| A | Head時系列数 | `prometheus_tsdb_head_series` |
| A | コンパクション失敗回数 | `prometheus_tsdb_compactions_failed_total` |
| A | WAL破損回数 | `prometheus_tsdb_wal_corruptions_total` |
| B | サンプル書き込み速度 | `prometheus_tsdb_head_samples_appended_total`（rate） |
| B | Headチャンク数 | `prometheus_tsdb_head_chunks` |
| B | クエリ処理時間 | `prometheus_engine_query_duration_seconds` |
| B | 同時実行クエリ数 | `prometheus_engine_queries` |
| C | Goランタイムメモリ使用量 | `go_memstats_alloc_bytes` |
| C | Goroutine数 | `go_goroutines` |

保存ブロック容量にはWAL等のすべてのディスク使用量が含まれるわけではない。

### 3.3 アラート・ルール評価

| 優先度 | 日本語表示名 | メトリクス |
|---|---|---|
| A | 発報中のアラート数 | `count(ALERTS{alertstate="firing"}) or vector(0)` |
| A | ルール評価失敗回数 | `prometheus_rule_evaluation_failures_total` |
| A | 通知送信失敗回数 | `prometheus_notifications_errors_total` |
| B | ルール評価処理時間 | `prometheus_rule_group_last_duration_seconds` |
| B | 通知送信待ち件数 | `prometheus_notifications_queue_length` |
| B | ルール評価未実行回数 | `prometheus_rule_group_iterations_missed_total` |

Prometheus自身の `/metrics` をスクレイプする。`ALERTS` はPrometheusのアラートルールが対象であり、Grafana管理アラートとは別である。

## 4. Loki：ログ監視

### 4.1 ログから算出する指標

| 優先度 | 日本語表示名 | 集計方法 |
|---|---|---|
| A | エラーログ件数 | ERRORの件数 |
| A | 重大エラー件数 | FATAL・CRITICALの件数 |
| A | コンテナ別エラー件数 | コンテナ単位のERROR集計 |
| A | 最新エラーログ | エラーログ一覧 |
| B | 警告ログ件数 | WARNの件数 |
| B | ログ出力件数 | 全ログ件数 |
| B | エラーログ発生率 | エラー件数 / 全ログ件数 |
| B | ログ出力データ量 | ログのバイト数 |
| B | エラー発生上位サービス | TOP N集計 |
| B | HTTP 5xx発生件数 | HTTPステータスによる抽出 |
| B | HTTP 4xx発生件数 | HTTPステータスによる抽出 |
| B | タイムアウト発生件数 | ログ内容による抽出 |
| C | 認証失敗件数 | 認証ログによる抽出 |
| C | リクエスト処理時間 | 数値フィールドから算出 |
| C | 例外種別ごとの発生件数 | 例外名による集計 |

### LogQLの例

JSONログに `level` フィールドがあり、ストリームラベルに `job` と `container` が存在すると仮定する。実際のラベル・ログ形式に合わせて調整する。

エラー件数（選択期間、Instantクエリ）：

```logql
sum(count_over_time({job=~".+"} | json | __error__="" | level=~"(?i)error|fatal|critical" [$__range]))
```

コンテナ別エラー推移：

```logql
sum by (container) (count_over_time({job=~".+"} | json | __error__="" | level=~"(?i)error|fatal|critical" [5m]))
```

最新エラーログ：

```logql
{job=~".+"} | json | __error__="" | level=~"(?i)error|fatal|critical"
```

### 4.2 Loki自身の稼働状況（Prometheus経由）

| 優先度 | 日本語表示名 | メトリクス |
|---|---|---|
| A | ログ受信件数 | `loki_distributor_lines_received_total` |
| A | ログ破棄・拒否件数 | `loki_discarded_samples_total` |
| A | ログ破棄・拒否データ量 | `loki_discarded_bytes_total` |
| A | APIリクエストエラー率 | `loki_request_duration_seconds_count` をステータス別に集計 |
| A | Panic発生回数 | `loki_panic_total` |
| B | ログ受信データ量 | `loki_distributor_bytes_received_total` |
| B | API応答時間 | `loki_request_duration_seconds_bucket`（histogram_quantile） |
| B | メモリ上のログストリーム数 | `loki_ingester_memory_streams` |
| B | メモリ上のチャンク数 | `loki_ingester_memory_chunks` |
| B | ストレージ書き込み待ち数 | `loki_ingester_flush_queue_length` |
| B | コンパクション最終成功時刻 | `loki_boltdb_shipper_compact_tables_operation_last_successful_run_timestamp_seconds`（該当構成のみ） |
| C | チャンク使用効率 | `loki_ingester_chunk_utilization` |
| C | オブジェクトストレージ操作失敗数 | `loki_objstore_bucket_operation_failures_total`（提供される場合） |

Lokiの内部メトリクスはバージョン、ストレージ方式、起動モードによって異なる。上記候補の実在は `/metrics` で確認する。ログ収集エージェント側の転送失敗も別途監視する。

## 5. Grafanaダッシュボード構成

| ID | ダッシュボード | 内容 |
|---|---|---|
| 01 | システム統合監視 | 疎通、コンテナ数、アラート、CPU・メモリ、エラー、OOM、ログ破棄 |
| 02 | コンテナ詳細監視 | CPU、メモリ、ディスク、ネットワーク、稼働時間、プロセス |
| 03 | アプリケーションログ監視 | エラー推移、警告、サービス別集計、最新ログ、検索 |
| 04 | 監視基盤ヘルスチェック | Prometheus・Loki自身の収集・保存・処理状態 |
| 05 | アプリケーション障害管理（将来） | BugSinkのIssue一覧、未解決件数、詳細画面へのリンク |

### 共通設計

- Variables：ホスト、環境、サービス、コンテナを選択可能にする。
- 表示名：日本語で統一し、内部メトリクス名とは分離する。
- Stat：現在値・期間内件数・稼働状態。
- Time series：CPU、メモリ、I/O、エラー推移。
- Bar gauge：コンテナ間のリソース使用量比較。
- Table / Logs：障害一覧・ログ詳細。
- Data links：統合監視から詳細ダッシュボードやBugSinkへ遷移する。
- ダッシュボードJSONはGitでバージョン管理する。

## 6. アラート閾値（初期案）

| 監視指標 | Warning | Critical |
|---|---|---|
| CPU使用率（割当上限比） | 80%以上・5分 | 95%以上・5分 |
| メモリ使用率 | 80%以上・5分 | 90%以上・5分 |
| ディスク使用率 | 80%以上 | 90%以上 |
| CPUスロットリング率 | 10%以上 | 25%以上 |
| OOM新規発生 | — | 1件以上 |
| 監視対象の疎通失敗 | 1分継続 | 3分継続 |
| ログ破棄・拒否 | 新規1件以上 | 継続的な発生 |
| コンパクション失敗 | 新規1件以上 | 継続的な発生 |
| WAL破損 | — | 新規発生 |
| ルール評価失敗 | 新規1件以上 | 継続的な発生 |
| エラーログ件数 | 平常時より急増 | サービスごとに定義 |

閾値は公式の一律推奨値ではない。実測値とサービスの重要度に応じて調整する。継続的発生の具体的な評価期間・件数は運用開始時に決定する。

## 7. 追加導入候補

| ツール | 補完する監視項目 | 推奨度 |
|---|---|---|
| Node Exporter | ホストOSのCPU・メモリ・ディスク・ロードアベレージ | 高 |
| Blackbox Exporter | HTTP・TCP・ICMP疎通、TLS証明書有効期限 | 高 |
| Grafana Alloy | ログ収集・転送経路、収集エージェントの状態 | 中〜高 |
| Docker状態監視用Exporter | 停止・再起動・Healthcheck | 中〜高 |
| PostgreSQL Exporter | DB接続数・クエリ・ロック | 利用時 |
| Redis Exporter | キャッシュ使用量・接続数 | 利用時 |
| Infinity Data Source | BugSink REST API連携 | 将来 |

## 8. 初期構築チェックリスト（20項目）

### 稼働監視

- [ ] 監視対象の疎通状態
- [ ] 観測中のコンテナ数
- [ ] コンテナ稼働時間
- [x] 発報中のアラート数

### リソース監視

- [ ] コンテナ別CPU使用量
- [ ] コンテナ別メモリ使用量
- [ ] メモリ使用率
- [ ] ファイルシステム使用量
- [ ] ディスク読み込み・書き込み速度
- [ ] ネットワーク送受信速度
- [ ] OOM発生回数

### ログ監視

- [ ] エラーログ件数
- [ ] 警告ログ件数
- [ ] コンテナ別エラー件数
- [ ] 最新エラーログ一覧

### 監視基盤監視

- [ ] Prometheusデータ収集状態
- [ ] Prometheus保存容量
- [ ] Prometheus時系列データ数
- [ ] Lokiログ受信件数
- [ ] Lokiログ破棄・拒否件数

## 9. 指標マスターの管理項目

将来のダッシュボード自動生成を考慮し、以下の属性を管理する。

| 属性 | 内容 |
|---|---|
| metric_key | 機械向け識別子 |
| display_name | 日本語表示名 |
| datasource | Prometheus / Loki / BugSink等 |
| category | CPU・メモリ・ログ等 |
| query | PromQL・LogQL等 |
| unit | 表示単位 |
| priority | A / B / C |
| warning_threshold | 警告閾値 |
| critical_threshold | 重大閾値 |
| evaluation_window | 評価期間 |
| description | 指標の意味・注意点 |

## 10. 実装時の注意事項

- カウンターは原則として `rate()` や `increase()` で評価する。
- Grafanaの時間範囲に応じて `$__rate_interval` や `$__range` を利用する。
- ラベルの集計粒度・ベクトルマッチングは実環境に合わせる。
- 欠損（No data）と正常値のゼロを区別する。ゼロ補完は収集状態を別途確認できる場合に限定する。
- cAdvisorの有効メトリクスは起動オプション、cgroup、ランタイムに依存する。
- 高カーディナリティなラベル（リクエストID等）を無制限に追加しない。
- 実環境のバージョン、収集済みメトリクス、ラベル、ログフォーマットは未確認。掲載クエリは実機未検証の設計例である。

## 11. 公式リファレンス

- [cAdvisor Prometheusメトリクス](https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md)
- [Prometheus Jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/)
- [Prometheus クエリ関数](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Loki メタ監視](https://grafana.com/docs/loki/latest/operations/meta-monitoring/metrics/)
- [Loki LogQLメトリクスクエリ](https://grafana.com/docs/loki/latest/query/metric_queries/)
- [Grafana Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)
- [BugSink Documentation](https://www.bugsink.com/docs/)
