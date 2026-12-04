# **监控、日志与可观测性 - DevOps 面试题（200 题）**

欢迎阅读**监控、日志与可观测性**专题全集，包含 **200 道全面的面试题及详细答案**，涵盖 OpenTelemetry（OTel）、Prometheus、PromQL、Grafana、Loki（LogQL）、Tempo（分布式追踪）、Thanos、Mimir、Alertmanager 和 eBPF 持续性能剖析。

---

## 🟢 **第一部分：可观测性基础、指标与 Prometheus（第 1–60 题）**

### **1. 监控与可观测性的根本区别是什么？**
**答案：** 监控根据静态阈值跟踪预定义指标（“系统是否正常运行？”）。可观测性是系统的一种属性，使工程师能够根据其外部遥测输出（指标、日志、追踪、性能剖析）推断内部状态，针对未预见的故障模式回答“系统为什么发生故障？”。

### **2. 解释可观测性的三大支柱，以及故障期间它们如何关联。**
**答案：**
1. **指标（可聚合数值）：** 轻量级时序数据，用于高层告警和健康看板（`rate(http_requests_total[5m])`）。
2. **日志（离散事件）：** 带时间戳的结构化 JSON 事件，记录具体执行上下文（`{"error":"DB connection timeout"}`）。
3. **追踪（请求旅程）：** 展示请求跨微服务的端到端传播过程，包括各 Span 延迟和数据库查询耗时。
- **关联：** **指标**（p99 延迟）触发告警 $\rightarrow$ 工程师点击 **Exemplar** 查看分布式**追踪**（Tempo），定位慢数据库查询 $\rightarrow$ 通过 `trace_id` 跳转到关联**日志**（Loki），查看准确的 SQL 异常。

### **3. 解释监控的四大黄金信号（Google SRE）。**
**答案：**
1. **延迟：** 处理请求所需的时间（区分成功与失败请求的延迟）。
2. **流量：** 系统承受的需求量（HTTP 请求数/秒、并发流会话数）。
3. **错误：** 显式失败（HTTP 5xx）或隐式失败（返回错误数据）的请求比例。
4. **饱和度：** 资源的满载程度（CPU 百分比、内存百分比、队列深度）。

### **4. 比较 RED 方法与 USE 方法。**
**答案：**
- **RED（用于请求驱动服务 / 微服务）：** **R**ate（请求速率/秒）、**E**rrors（失败请求数/秒）、**D**uration（延迟分布）。
- **USE（用于基础设施与硬件资源）：** **U**tilization（资源忙碌时间百分比）、**S**aturation（队列积压）、**E**rrors（错误事件数）。

### **5. 什么是 Prometheus？它基于拉取的架构如何工作？**
**答案：** 开源时序数据库和监控系统。利用 Kubernetes 服务发现，定期从应用和 Exporter 暴露的 HTTP `/metrics` 端点抓取（拉取）纯文本指标，将样本存入自有的本地 TSDB 引擎。

### **6. 解释 Prometheus 的四种核心指标类型。**
**答案：**
1. **Counter（计数器）：** 单调递增的累计指标（仅重启时重置），例如 `http_requests_total`。
2. **Gauge（仪表）：** 可任意增减的数值，例如 `node_memory_utilization_bytes`。
3. **Histogram（直方图）：** 采样观测值（请求时长），按可配置桶区间计数（`le="0.1"`、`le="0.5"`）。
4. **Summary（摘要）：** 采样观测值，并在客户端按滑动时间窗口计算 phi 分位数（p50、p90、p99）。

### **7. 什么是 Prometheus Exporter？**
**答案：** 轻量级代理，将未原生输出 Prometheus 指标的第三方系统遥测数据转换为指标，并通过 `/metrics` 暴露（例如 `node_exporter`、`mysqld_exporter`、`blackbox_exporter`）。

### **8. PromQL 中 `rate()` 与 `irate()` 的关键区别是什么？**
**答案：**
- **`rate(v[range])`：** 计算整个范围窗口内每秒平均增长率（例如 `rate(http_requests_total[5m])`），会平滑尖峰。**告警规则和 SLO 计算必须使用它。**
- **`irate(v[range])`：** 仅依据范围内**最后两个数据点**计算瞬时速率，显示波动的高频尖峰，适合实时看板。

### **9. PromQL 的 `histogram_quantile()` 如何计算 p99 延迟？**
**答案：**
```promql
histogram_quantile(
  0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```
在第 99 百分位所在的桶边界（`le`）内插值，估算全部服务实例的 p99 延迟。

### **10. 什么是指标高基数？为什么会使 Prometheus 崩溃？**
**答案：**基数是所有标签组合相乘后产生的唯一时间序列总数。加入高基数标签（`user_id`、`email`、`order_id`）会使 Prometheus TSDB 索引内存指数增长，导致 OOM 崩溃。高基数数据应放在**日志或追踪**中，绝不能放入指标标签。

### **11. 什么是 Prometheus Exemplar？**
**答案：** 直接附加到 Prometheus TSDB 指标样本上的特定 Trace ID 引用。在 Grafana 中点击延迟尖峰数据点，即可一键打开 Grafana Tempo 中对应的分布式追踪。

### **12. 什么是 Grafana？它在现代可观测性中发挥什么作用？**
**答案：** 开源可视化和分析平台，连接异构数据源（Prometheus、Loki、Tempo、Elasticsearch、CloudWatch），展示统一看板、告警和关联遥测视图。

### **13. Prometheus 中的 Alertmanager 是什么？**
**答案：**处理 Prometheus 等客户端应用发送的告警。在向 PagerDuty、Slack、Opsgenie 或电子邮件发送通知前，负责**去重、分组、路由、抑制和静默**。

### **14. 什么是 Alertmanager 的抑制和分组？**
**答案：**
- **分组：** 将多个关联告警合并为一条通知（例如节点上 50 个 Pod 崩溃，只发送 1 条 Slack 通知）。
- **抑制：** 相关严重告警触发时，屏蔽低优先级告警（例如触发 `NodeDown` 时，抑制该节点的 `PodCrashLooping` 告警）。

### **15. 什么是 Grafana Loki？它与 Elasticsearch 有何区别？**
**答案：**
- **Elasticsearch：** 索引每行日志的全部原始文本内容（CPU 和存储开销高）。
- **Grafana Loki：** “类似 Prometheus，但用于日志。”**只索引元数据标签**（例如 `namespace="prod"`、`app="payment"`），将压缩后的原始日志文本块存入廉价对象存储（S3），运维成本降低超过 80%。

### **16. Grafana Loki 中的 LogQL 是什么？**
**答案：**
受 Prometheus 启发的日志查询语言：
- **日志流查询：** `{app="payment", env="prod"} |= "status=failed" | json | error_code != 200`
- **基于日志的指标查询：** `sum(rate({app="payment"} |= "ERROR" [5m])) by (region)`（从原始日志文本推导实时错误率指标）。

### **17. 什么是 Grafana Tempo？**
**答案：** 分布式追踪后端，无需 Elasticsearch，直接将原始 Span 存入廉价云对象存储（Amazon S3、GCS），使用从日志或指标获得的 `trace_id` 查询追踪。

### **18. 比较用于长期保存 Prometheus 指标的 Thanos 与 Grafana Mimir。**
**答案：**
- **Thanos：** 在 Prometheus 实例上部署 Sidecar，将指标上传至 S3，再通过 Thanos Querier 查询。
- **Grafana Mimir：** 可大规模扩展的多租户时序数据库，直接接收 Prometheus Remote Write，提供高可用全局查询和自动降采样。

### **19. 什么是 OpenTelemetry（OTel）？**
**答案：** CNCF 厂商中立框架，提供标准化 API、SDK 和采集器工具，在多语言微服务架构中生成、收集、转换和导出遥测数据（指标、日志、追踪）。

### **20. 解释 OpenTelemetry Collector 架构（Receiver、Processor、Exporter）。**
**答案：**
- **Receiver（接收器）：** 接收各种格式的遥测数据（OTLP、Prometheus、Jaeger）。
- **Processor（处理器）：** 批处理请求（`batch`）、脱敏个人信息/密钥（`redaction`）、采样追踪（`tail_sampling`）。
- **Exporter（导出器）：** 转换并向后端导出遥测数据（Prometheus、Tempo、Loki、Datadog）。

### **21. 什么是分布式追踪？Span 与 Trace 有何区别？**
**答案：**
- **Trace：** 请求跨分布式服务完整端到端旅程的表示。
- **Span：** Trace 中单个连续工作单元（例如 HTTP 请求或 SQL 查询），包含开始/结束时间戳、Span 上下文、标签和日志。

### **22. 什么是 W3C TraceContext？**
**答案：** 跨微服务边界传播的标准 HTTP 请求头：
- `traceparent`：编码版本、`trace-id`、`parent-span-id` 和追踪标志。
- `tracestate`：携带厂商特定路由元数据。

### **23. 比较分布式追踪的尾部采样与头部采样。**
**答案：**
- **头部采样：** 在请求*开始*时决定是否采样（例如随机保留 5%），可能漏掉关键下游错误。
- **尾部采样：** OTel Collector 在内存中缓冲整个 Trace 直到结束，保留**所有包含 HTTP 5xx 错误或延迟 $> 2\text{s}$ 的 Trace**，丢弃正常的 200 OK Trace。

### **24. 什么是使用 Pyroscope / Parca 的持续性能剖析？**
**答案：**利用低开销 **eBPF 探针**，持续从生产工作负载收集运行时 CPU、内存分配及线程竞争调用栈，以交互式**火焰图**展示瓶颈。

### **25. Cilium 中用于网络可观测性的 eBPF Hubble 是什么？**
**答案：** 利用 Linux 内核 eBPF 探针，可视化服务间通信依赖图、网络延迟、TCP 丢包、DNS 查询失败和 HTTP 状态码，无需应用插桩。

### **26. 什么是 SLO 多窗口多燃烧率告警？**
**答案：**Google SRE 最佳实践：当错误预算的**燃烧率**将在关键时间内耗尽预算时告警（例如 1 小时与 5 分钟窗口中出现 14.4 倍燃烧率，将消耗 2% 预算 $\rightarrow$ 立即呼叫值班人员）。

### **27. 什么是 Prometheus Remote Write 和 WAL？**
**答案：** Prometheus 立即将收到的样本写入磁盘预写日志（WAL）。Remote Write 使用 snappy 压缩的 Protocol Buffers 将指标流式传至长期存储（Mimir）。远程端点不可达时，恢复后 Prometheus 会从 WAL 重放缓冲指标。

### **28. 比较合成监控与真实用户监控（RUM）。**
**答案：**
- **合成监控：** 自动机器人定期执行模拟用户旅程（结账、登录），在真实用户受影响前验证可用性。
- **真实用户监控（RUM）：** 直接在终端用户浏览器内捕获遥测数据，测量真实页面加载延迟和 JavaScript 错误。

### **29. 用于边缘日志采集的 Vector 与 Fluent Bit 是什么？**
**答案：** 用 Rust（Vector）或 C（Fluent Bit）编写的高性能轻量级日志转发器，以 DaemonSet 形式运行于 Kubernetes 节点（内存 $< 30\text{MB}$），解析容器日志并流式发送至 Loki/Kafka/Elasticsearch。

### **30. 如何使用 PromQL `predict_linear()` 主动预警磁盘空间？**
**答案：**
```promql
predict_linear(node_filesystem_free_bytes[4h], 24 * 3600) < 0
```
当前磁盘消耗速率表明文件系统将在**未来 24 小时内**耗尽空间时告警。

### **31. Prometheus 中的 Blackbox Exporter 是什么？**
**答案：** 通过 HTTP、HTTPS、DNS、TCP 和 ICMP 探测外部端点，验证可用性、响应延迟和 SSL 证书到期时间。

### **32. 什么是 Node Exporter？**
**答案：** 暴露 Linux 主机硬件和操作系统指标（CPU 利用率、内存使用、磁盘 I/O、网络流量），供 Prometheus 抓取。

### **33. 什么是 Kube-State-Metrics（KSM）？**
**答案：** 监听 Kubernetes API Server，输出 Kubernetes 对象健康和状态指标（Deployment 副本数、Pod 阶段、资源限制）。

### **34. 比较 OpenSearch 与 Elasticsearch。**
**答案：** OpenSearch 是 Elastic 将许可证更改为 SSPL 后，由 AWS 和社区创建的 Elasticsearch 与 Kibana 的完全开源分支（Apache 2.0）。

### **35. 什么是结构化日志（JSON）？为什么必须使用它？**
**答案：** 以 JSON 对象格式输出日志（`{"timestamp":"...","level":"info","user_id":"123"}`），避免脆弱的正则解析，让日志采集器直接摄取原生字段，实现即时索引和过滤。

### **36. 什么是 OpenTelemetry 分布式上下文 Baggage？**
**答案：** 将任意键值对（例如 `tenant_id="enterprise_456"`）随追踪上下文跨网络边界传播，让下游 Span 为指标和日志附加业务上下文。

### **37. 什么是 Prometheus 告警去重与指纹？**
**答案：** Prometheus 根据告警的全部标签名和值计算哈希（指纹）。Alertmanager 使用该指纹，对以高可用配对方式抓取相同目标的冗余 Prometheus 服务器发来的告警去重。

### **38. 什么是 Grafana 看板即代码（jsonnet / grafonnet）？**
**答案：** 通过 Jsonnet 或 TypeScript 以编程方式定义 Grafana 看板，实现版本控制、代码审查和自动化 CI/CD 部署。

### **39. 比较 Prometheus 抓取间隔与评估间隔。**
**答案：**
- **`scrape_interval`：** Prometheus 查询目标 `/metrics` 端点的频率（例如每 15 秒）。
- **`evaluation_interval`：** Prometheus 评估记录规则和告警规则的频率（例如每 30 秒）。

### **40. 什么是 Prometheus 记录规则？**
**答案：** 预先计算常用或计算开销高的 PromQL 表达式，将结果保存为新的时间序列，加速看板查询：
```yaml
groups:
  - name: custom_rules
    rules:
      - record: job:http_requests_total:rate5m
        expr: sum(rate(http_requests_total[5m])) by (job)
```

### **41. 什么是 Prometheus TSDB 块压实？**
**答案：** 将较小的 2 小时 TSDB 内存映射块合并为磁盘上较大的 24 小时持久块，压实数据块并清理已删除序列。

### **42. 比较 Prometheus Head 块与持久块。**
**答案：**
- **Head 块：** 内存块，保存已写入预写日志（WAL）的当前实时样本。
- **持久块：** 磁盘上不可变、已压实的历史块，保存原始数据块和索引文件。

### **43. 什么是 Alertmanager 静默？**
**答案：** 在计划维护窗口内，根据标签匹配器（例如 `service="payment"`）暂时屏蔽特定告警通知。

### **44. 什么是 Alertmanager 路由树？**
**答案：** Alertmanager 的层次路由配置，根据匹配标签将告警路由至不同通知接收器（警告发往 Slack，严重告警发往 PagerDuty）。

### **45. 什么是 Grafana 统一告警？**
**答案：** Grafana 内的集中告警引擎，可通过单一 UI 或 API 为异构数据源（Prometheus、Loki、CloudWatch、PostgreSQL）创建和管理告警。

### **46. 什么是 Prometheus 重标签配置（`relabel_configs` 与 `metric_relabel_configs`）？**
**答案：**
- **`relabel_configs`：** 在抓取*之前*根据目标元数据标签修改、过滤或丢弃抓取目标。
- **`metric_relabel_configs`：** 在抓取*之后*、存入 TSDB *之前*修改、过滤或丢弃单个指标样本。

### **47. 什么是 LogQL 基数聚合？**
**答案：** 在 Loki 中统计日志字段的唯一值（例如 `count_over_time({app="auth"} | json | unwrap user_id [1h])`）。

### **48. 什么是 OpenTelemetry 语义约定？**
**答案：** 跨语言的遥测属性标准命名规则（例如 `http.request.method`、`db.system`、`rpc.service`）。

### **49. 什么是 OpenTelemetry OTLP 协议？**
**答案：** OpenTelemetry 原生传输协议，通过 gRPC 或 HTTP/protobuf 传输以 Protocol Buffers 编码的遥测数据。

### **50. 可观测性中的 eBPF 内核探测是什么？**
**答案：** 将沙箱化字节码附加到 Linux 内核 tracepoint 和 kprobe，以亚微秒级开销测量执行时长与丢包。

### **51. 什么是 Prometheus DeadMansSwitch（Watchdog）？**
**答案：** 配置为全天候持续触发的告警。它路由至外部监控服务（Dead Man's Snitch / PagerDuty），验证整个 Prometheus $\rightarrow$ Alertmanager 告警流水线存活。

### **52. 什么是 Grafana Agent / Grafana Alloy？**
**答案：** 基于 OpenTelemetry 和 Prometheus 的轻量级厂商中立遥测采集器，以单个二进制文件采集指标、日志、追踪和性能剖析。

### **53. 什么是分布式追踪的 Span 上下文？**
**答案：** 包含 `TraceID`、`SpanID`、`TraceFlags` 和 `TraceState` 的不可变元数据，通过 HTTP/gRPC 请求头跨进程边界传递。

### **54. 什么是 Grafana Loki 日志流？**
**答案：** 具有完全相同的唯一标签集合的一串日志行，以压缩数据块形式存储在对象存储中。

### **55. 比较 OpenTelemetry 自动插桩与手动插桩。**
**答案：**
- **自动插桩：** 对字节码/运行时插桩（Java Agent、eBPF、Python monkey-patching），无需修改代码。
- **手动插桩：** 开发者直接在代码中使用 OTel SDK 创建自定义 Span，记录业务属性。

### **56. 什么是 OpenTelemetry 资源属性？**
**答案：** 附加到某进程所输出全部遥测数据的实体元数据（例如 `service.name="order-api"`、`service.version="1.4.0"`、`deployment.environment="prod"`）。

### **57. 什么是 Jaeger 追踪？**
**答案：** 由 Uber 开发的 CNCF 开源分布式追踪平台，用于监控和排查微服务事务。

### **58. 什么是 Prometheus Pushgateway？**
**答案：** 中间指标缓存，让短暂批处理作业（Prometheus 抓取前就会退出）能够推送指标。

### **59. 什么是 Grafana 变量 / 模板查询？**
**答案：** 看板内的动态下拉变量，让用户按集群、命名空间、Pod 或区域即时过滤面板。

### **60. 什么是 OpenTelemetry Collector 内存限制处理器？**
**答案：** OTel Collector 进程接近分配的内存阈值时，丢弃或暂停接收遥测批次，防止 OOM 崩溃。

---

## 🟡 **第二部分：高级 PromQL、分布式追踪与流水线扩展（第 61–130 题）**

### **61. 如何使用 PromQL 计算错误率百分比？**
**答案：**
```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100
```

### **62. 如何使用 PromQL 计算 Kubernetes 每个容器的 CPU 利用率百分比？**
**答案：**
```promql
sum(rate(container_cpu_usage_seconds_total{container!="", container!="POD"}[5m])) by (pod, namespace)
/
sum(kube_pod_container_resource_limits{resource="cpu"}) by (pod, namespace) * 100
```

### **63. PromQL 中 `increase()` 与 `rate()` 有何区别？**
**答案：**
- `rate()` 计算每秒平均增长率。
- `increase()` 计算范围窗口内的绝对总增量（`increase(v[1h]) = rate(v[1h]) * 3600`）。

### **64. 什么是 PromQL 向量匹配（`on()`、`ignoring()`、`group_left()`、`group_right()`）？**
**答案：** 算术运算时匹配两个向量序列的标签：
- `on(label)`：仅按指定标签匹配。
- `ignoring(label)`：匹配时忽略指定标签。
- `group_left`：多对一关系。
- `group_right`：一对多关系。

### **65. 如何在 OTel Collector 中实现尾部采样以捕获错误？**
**答案：**
```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    expected_trajectories: 100000
    policies:
      - name: status_code_policy
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: latency_policy
        type: latency
        latency: { threshold_ms: 2000 }
      - name: probabilistic_policy
        type: probabilistic
        probabilistic: { sampling_percentage: 5.0 }
```

### **66. 什么是 OpenTelemetry 基于 TraceID 比例的采样器？**
**答案：** 在 SDK 层配置的头部采样器，根据 Trace ID 哈希确定性地采样一定比例的 Trace。

### **67. 什么是 Grafana Tempo 的追踪到日志及日志到追踪关联？**
**答案：** 在 Grafana 的 Tempo 数据源设置中配置映射 `traceId` 属性的 LogQL/Loki 查询，实现追踪与日志之间一键双向跳转。

### **68. 比较 Thanos Querier 与 Thanos Store Gateway。**
**答案：**
- **Thanos Querier：** 无状态查询引擎，跨实时 Prometheus Sidecar 和 Store Gateway 执行 PromQL 查询，并对高可用样本去重。
- **Thanos Store Gateway：** 直接查询云对象存储（S3）中的长期历史块。

### **69. 什么是 Thanos Compactor？**
**答案：** 单实例后台服务，对 S3 中的历史 TSDB 块执行降采样（5 分钟和 1 小时分辨率）及保留策略。

### **70. Grafana Mimir 的架构是什么（Ingester、Distributor、Querier、Compactor）？**
**答案：**
- **Distributor：** 无状态接收器，验证并哈希传入的 OTLP/Prometheus 样本。
- **Ingester：** 有状态服务，在内存中保存序列并写入 WAL 数据块。
- **Querier：** 无状态 PromQL 执行引擎，查询 Ingester 和 Store Gateway。
- **Compactor：** 合并并降采样 S3 中的长期存储块。

---

## 🔴 **第三部分：生产诊断、故障排查流程与 SRE 场景（第 71–200 题）**

### **71. 场景：生产环境 p99 延迟激增至 10 秒，但 CPU、内存与数据库指标正常。如何利用分布式追踪定位根因？**
**答案：**
1. 在故障窗口内，通过 Grafana Tempo 筛选时长 $> 5\text{s}$ 且 HTTP 状态为 200 的 Trace。
2. 检查 Span 瀑布图，定位导致延迟的具体 Span。
3. 识别隐藏瓶颈：未批处理的串行 N+1 HTTP 调用、线程池竞争，或外部第三方 Webhook 超时并触发 10 秒回退。

### **72. 场景：Prometheus 每天上午 9:00 因 OOM 崩溃。如何诊断并修复内存暴涨？**
**答案：**
1. 查询 TSDB 状态 API：`GET /api/v1/status/tsdb`，找出标签组合最多的指标。
2. 检查是否有新微服务暴露动态标签（`user_id` 或随机 GUID）。
3. 在 Prometheus 抓取配置中设置 `metric_relabel_configs`，删除导致问题的高基数标签：
   ```yaml
   metric_relabel_configs:
     - action: labeldrop
       regex: "user_id|session_token"
   ```

### **73. 使用 OpenTelemetry 和 Kafka 设计具备高吞吐韧性的企业可观测性流水线。**
**答案：**
```
[ 应用 Pod (OTel SDK) ] ➔ [ 本地 OTel Collector DaemonSet ]
                                     │
                                     ▼
                         [ Apache Kafka 集群 ] (峰值流量缓冲)
                                     │
                                     ▼
                       [ 中央 OTel Collector 集群 ]
                                     │
                ┌────────────────────┼────────────────────┐
                ▼                    ▼                    ▼
       [ Prometheus / Mimir ]  [ Grafana Tempo ]    [ Grafana Loki ]
```

### **74. 场景：容器日志堆积使 Kubernetes 节点磁盘占用达到 100%，Pod 被驱逐且 kubelet 故障。如何恢复并防止复发？**
**答案：**
1. **立即恢复：** 删除轮转日志归档（`find /var/log/pods -name "*.gz" -delete`），清理容器镜像（`crictl rmi --prune`）。
2. **永久修复：** 在 `kubelet-config.yaml` 中配置容器运行时日志限制：
   ```yaml
   containerLogMaxSize: "50Mi"
   containerLogMaxFiles: 3
   ```

### **75. 为 99.9% SLO 编写完整的 Alertmanager 多窗口多燃烧率告警规则。**
**答案：**
```yaml
groups:
  - name: payment-slo-alerts
    rules:
      - alert: PaymentErrorBudgetBurnFast
        expr: |
          (
            job:http_requests_errors:rate5m{job="payment"}
            /
            job:http_requests_total:rate5m{job="payment"}
          ) > (14.4 * (1 - 0.999))
          and
          (
            job:http_requests_errors:rate1h{job="payment"}
            /
            job:http_requests_total:rate1h{job="payment"}
          ) > (14.4 * (1 - 0.999))
        for: 2m
        labels:
          severity: page
        annotations:
          summary: "Fast Error Budget Burn (14.4x) on Payment Service"
```

### **76. 如何跨异步 Kafka 消息队列实现端到端追踪关联？**
**答案：**
1. **生产者：** 将 OpenTelemetry 追踪上下文注入 Kafka 记录头（`traceparent`、`tracestate`）。
2. **代理：** 随消息载荷持久化并路由这些头。
3. **消费者：** 从收到的记录提取 `traceparent`，将其作为执行 Span 的父上下文，在异步边界间建立连续完整的追踪图。

### **77. 什么是 Grafana 合成监控？它如何与 Prometheus 集成？**
**答案：** 从全球边缘位置对生产域名执行自动化 HTTP、DNS、TCP 和 SSL 探测，将结果写为原生 Prometheus 时间序列指标（`probe_success`、`probe_duration_seconds`），交给 Alertmanager 统一告警。

### **78. 比较 eBPF Parca 与 Pyroscope 的全系统持续性能剖析。**
**答案：** 两者均利用 Linux eBPF 内核探针，以固定频率采样机器上全部进程的 CPU 指令指针，开销 $< 1\%$，无需修改应用代码，同时分析内核和用户态应用。

### **79. 场景：工程师将无效语法写入 Alertmanager 配置，导致生产告警中断。如何为可观测性即代码实现 CI/CD？**
**答案：**
1. 将全部看板、规则和 Alertmanager 配置保存在 Git。
2. 运行自动化 CI 检查和测试：
   - `promtool check rules rules.yaml`
   - `promtool test rules test.yaml`
   - `amtool check-config alertmanager.yaml`
3. 仅在 CI 通过后，通过 GitOps（ArgoCD / Prometheus Operator CRD）部署配置。

### **80. 什么是 OpenTelemetry 数据库 Span 语义约定？**
**答案：** 标准属性：`db.system="postgresql"`、`db.name="orders"`、`db.statement="SELECT * FROM users WHERE id = ?"`、`db.operation="SELECT"`。

### **81. 什么是 Prometheus 过期处理？**
**答案：** 目标停止暴露某个时间序列后，Prometheus 在 5 分钟后用过期标记标注该序列，使范围查询干净地结束，避免绘制水平直线。

### **82. 什么是 Grafana Loki 数据块压实？**
**答案：** 将同一天的小日志流块合并为 S3 中的大型压缩块，提高查询速度并降低对象存储 API 成本。

### **83. 什么是 Alertmanager 路由匹配器（`matchers` 与 `match_re`）？**
**答案：**
- `matchers: [severity = critical, team = payments]`：精确字符串匹配。
- `match_re`：对标签值执行正则匹配。

### **84. 什么是 OpenTelemetry Span 类型（`SERVER`、`CLIENT`、`PRODUCER`、`CONSUMER`、`INTERNAL`）？**
**答案：**
- `SERVER`：同步入站请求。
- `CLIENT`：同步出站请求。
- `PRODUCER`：异步消息发布。
- `CONSUMER`：异步消息处理。
- `INTERNAL`：内部业务逻辑计算。

### **85. 什么是 Prometheus 原生直方图（稀疏直方图）？**
**答案：** 采用指数桶布局，动态调整桶分辨率，无需在代码中配置固定 `le` 阈值，降低存储占用并提高分位数精度。

### **86. 什么是 Grafana Canvas 面板？**
**答案：** 交互式可视化面板，让工程师绘制自定义架构图、服务器机架和网络拓扑，并叠加实时指标值。

### **87. 什么是 OpenTelemetry 批处理器？**
**答案：** 网络发送前对 Span、日志和指标分批（`send_batch_size: 1024`、`timeout: 1s`），最大化网络吞吐量并减少 HTTP 握手开销。

### **88. 什么是 LogQL 行格式过滤器？**
**答案：** 使用 `| line_format "{{.timestamp}} - {{.level}} - {{.message}}"` 即时重新格式化原始日志文本。

### **89. 什么是 Prometheus 外部标签？**
**答案：** 附加到 Prometheus 实例输出全部指标的全局标签（例如 `cluster="us-east-1-prod"`），支持 Thanos/Mimir 跨集群聚合。

### **90. 什么是 Grafana 告警通知策略？**
**答案：** Grafana 内嵌套的策略树，根据告警标签匹配器决定哪些联系点（Slack、Opsgenie、Webhook）接收通知。

### **91. 什么是 OpenTelemetry 尾部采样的概率策略？**
**答案：** 除保留全部错误 Trace 外，保留固定比例（例如 1%）的成功快速请求，作为正常流量行为基线。

### **92. 什么是通过 Compactor 实现的 Loki 保留策略？**
**答案：** 配置 `table_manager` 或 `compactor`，从云对象存储中自动删除超过 $N$ 天的日志块（例如 `retention_period: 30d`）。

### **93. 什么是 Prometheus 目标离线告警？**
**答案：** 对持续 2 分钟的 `up == 0` 告警，及时发现崩溃的抓取目标或停止工作的 Exporter 实例。

### **94. 什么是 OpenTelemetry 属性脱敏处理器？**
**答案：** 导出前自动掩码或删除 Span 属性和日志中的敏感个人信息字段（信用卡号、密码、授权令牌）。

### **95. 什么是 Grafana 追踪到指标关联？**
**答案：** 根据 OpenTelemetry Trace Span，实时自动生成 Prometheus 速率和延迟指标查询。

### **96. 什么是 Prometheus 内存映射文件（mmap）？**
**答案：** TSDB 利用操作系统虚拟内存 mmap，直接从磁盘缓存读取数据块，避免在 Prometheus 进程中分配双份堆内存。

### **97. 什么是 Grafana Mimir 多租户？**
**答案：** 使用 `X-Scope-OrgID` HTTP 请求头强制严格租户隔离，为每个租户隔离指标、看板和告警规则。

### **98. 什么是 OpenTelemetry Span 事件？**
**答案：** Span 内带时间戳的注解，记录某时刻的微事件（例如“cache_miss”“token_validated”），并带自定义键值属性。

### **99. 什么是 Prometheus Blackbox SSL 证书过期告警？**
**答案：** SSL 证书将在不足 14 天内过期时告警：
```promql
probe_ssl_earliest_cert_expiry - time() < 14 * 86400
```

### **100. Grafana Loki 日志过滤流水线应采用什么顺序？**
**答案：** 优化查询性能的最佳实践顺序：标签匹配器（`{app="api"}`）$\rightarrow$ 行过滤器（`|= "error"`）$\rightarrow$ 解析器（`| json`）$\rightarrow$ 标签过滤器（`| status_code >= 500`）。

### **101. 什么是 OpenTelemetry Prometheus Remote Write 导出器？**
**答案：** 将 OTel 指标转换为 Prometheus Remote Write Protocol Buffers，并流式发送至 Prometheus/Mimir 后端。

### **102. 什么是 Prometheus 抓取超时（`scrape_timeout`）？**
**答案：** Prometheus 等待目标 `/metrics` 端点返回数据的最长时长；超过后中止抓取并记录抓取失败。

### **103. 什么是 Grafana 插件架构？**
**答案：** 模块化扩展系统，支持数据源插件（连接新数据库）、面板插件（自定义图表）和应用插件（集成套件）。

### **104. 什么是 Alertmanager 重复间隔（`repeat_interval`）？**
**答案：** 对仍在触发的告警重新发送通知前需要等待的时间（例如每 4 小时）。

### **105. 什么是 OpenTelemetry SDK Trace Provider？**
**答案：** 应用进程内有状态的注册对象，管理 Tracer 实例、Span 处理器和采样器。

### **106. 什么是 Prometheus 标签值正则匹配（`=~` 与 `!~`）？**
**答案：**
- `=~`：选择匹配正则表达式的标签。
- `!~`：选择不匹配正则表达式的标签。

### **107. 什么是 Grafana Explore 模式？**
**答案：** 用于临时调试、日志分析（Loki）、追踪检查（Tempo）和 PromQL 指标探索的交互式排障空间，无需修改已保存的看板。

### **108. 什么是 Alertmanager 分组等待时间（`group_wait`）？**
**答案：** 发送首条通知前缓冲初始告警的时间，以将多个关联告警合并（例如 30 秒）。

### **109. 什么是 OpenTelemetry Jaeger 导出器弃用？**
**答案：** Jaeger 原生接收 OTLP；直接使用 Jaeger 客户端 SDK 的方式已弃用，推荐标准 OTel SDK。

### **110. 什么是 Prometheus 处理中请求限制（`max_requests_inflight`）？**
**答案：** 限制 API 服务器同时处理的 PromQL 查询数，防止失控的看板负载耗尽内存。

### **111. 什么是 Grafana Live / WebSocket？**
**答案：** 实时流协议，通过持久 WebSocket 连接将采集器的实时指标更新直接推送到看板面板。

### **112. 什么是 Alertmanager 分组间隔（`group_interval`）？**
**答案：** 向已有触发告警组新增告警实例时，再次发送通知前的等待时间（例如 5 分钟）。

### **113. 比较 OpenTelemetry 追踪上下文注入与提取。**
**答案：**
- **注入：** 将 `traceparent` 请求头写入出站 HTTP/gRPC 请求。
- **提取：** 读取入站 HTTP/gRPC 请求的 `traceparent` 请求头，建立 Span 父子关联。

### **114. 比较 Prometheus 范围向量与即时向量。**
**答案：**
- **即时向量：** 某个时间戳上每条时间序列的单一当前值（`http_requests_total`）。
- **范围向量：** 某时间窗口内的历史样本集合（`http_requests_total[5m]`），为 `rate()` 等函数所需。

### **115. 什么是 Grafana 看板版本历史？**
**答案：** 内置版本管理，跟踪看板每次保存，支持即时可视化差异比较和一键回滚。

### **116. Alertmanager Webhook 载荷的结构是什么？**
**答案：** 发送给外部故障管理系统的标准化 JSON 文档，包含告警元数据、状态（`firing`/`resolved`）、标签、注解和时间戳。

### **117. 什么是 OpenTelemetry 插桩作用域？**
**答案：** 标识生成 Span 的具体库或模块（例如 `io.opentelemetry.spring-webmvc`）。

### **118. 什么是 Prometheus 标签删除操作（`labeldrop`）？**
**答案：** 在指标重标签阶段，删除匹配正则表达式的指定标签，降低 TSDB 基数。

### **119. 什么是 Grafana 组织多租户？**
**答案：** Grafana 内部逻辑分区，将看板、数据源和用户隔离至独立组织空间。

### **120. 什么是 Alertmanager 通知模板？**
**答案：** 自定义 Go text/template 定义，将 Slack、电子邮件和 Webhook 消息格式化为丰富易读的故障告警。

### **121. 什么是 OpenTelemetry Zipkin 兼容性？**
**答案：** OTel Collector 接收旧式 B3 传播头和 Zipkin JSON Span，将其转换为标准 OTLP。

### **122. 什么是 Prometheus 指标重置处理？**
**答案：**`rate()` 和 `increase()` 自动检测计数器值下降（Pod/进程重启导致），并修正重置影响。

### **123. 什么是 Grafana 库面板？**
**答案：** 跨多个看板共享的可复用面板；修改库面板会更新所有引用它的看板。

### **124. 什么是 Alertmanager 静默过期？**
**答案：** 静默在计划结束时间后自动过期，无需人工干预即可恢复正常告警呼叫。

### **125. 什么是 OpenTelemetry Span 链接？**
**答案：** 将一个 Span 链接到一个或多个无关 Trace 的 Span，捕获异步批处理和事件流中的因果关系。

### **126. 什么是 Prometheus 子查询（`rate(v[1m])[30m:1m]`）？**
**答案：** 对即时查询的结果，在历史时间窗口中执行范围查询。

### **127. 什么是 Grafana 无服务器云监控？**
**答案：** 通过托管 IAM 集成，将 AWS CloudWatch、Azure Monitor 和 Google Cloud Monitoring 指标原生接入 Grafana。

### **128. 什么是 Alertmanager 高可用 Gossip 协议？**
**答案：** Alertmanager 实例通过 Mesh Gossip（UDP/TCP 端口 9094）通信，跨集群同步活动告警、静默和通知状态。

### **129. 什么是 OpenTelemetry 日志数据模型？**
**答案：** 标准化日志事件模型，包含 Timestamp、ObservedTimestamp、SeverityNumber、SeverityText、Body、Attributes、TraceID 和 SpanID。

### **130. 什么是 Prometheus 指标重标签操作 `keep`？**
**答案：** 在抓取重标签阶段，删除所有标签不匹配指定正则表达式的指标序列。

### **131. 什么是 Grafana 公共看板？**
**答案：** 为特定看板面板生成可公开分享的只读 URL，无需用户身份验证。

### **132. 什么是 Alertmanager PagerDuty 集成？**
**答案：** 直接向 PagerDuty Events API v2 发送结构化故障事件，Prometheus 将告警标记为已恢复时，自动解除 PagerDuty 中的故障。

### **133. 什么是 OpenTelemetry Collector Filelog 接收器？**
**答案：** 直接从磁盘跟踪、解析、多行聚合和摄取容器日志文件，无需第三方日志守护进程。

### **134. 什么是 Prometheus 指标重标签操作 `replace`？**
**答案：** 通过正则匹配和源标签字符串插值，构造或覆盖目标标签值。

### **135. 什么是 Grafana Tempo 搜索（TempoQL）？**
**答案：** 直接针对云对象存储，按时长、状态码、Span 名称和自定义属性搜索分布式 Trace。

### **136. 什么是 Alertmanager Slack Webhook 操作？**
**答案：** 将触发的告警格式化后发送至 Slack 频道，包含按严重程度着色的标识条（严重为红色，警告为黄色）和直接指向操作手册的链接。

### **137. 什么是 OpenTelemetry 导出器重试与退避？**
**答案：** 自动缓冲网络导出失败的数据，并以指数退避重试，抵御短暂网络故障。

### **138. 什么是 Prometheus 范围查询 API（`/api/v1/query_range`）？**
**答案：** 在指定时间范围（`start`、`end`、`step`）内评估 PromQL 表达式，绘制时序折线图。

### **139. 什么是 Grafana Enterprise RBAC？**
**答案：** 细粒度角色访问控制，为特定看板文件夹和数据源分配权限（`viewer`、`editor`、`admin`）。

### **140. 什么是 Alertmanager Opsgenie 集成？**
**答案：** 将告警载荷路由至 Opsgenie API，动态映射优先级（严重为 P1，警告为 P3）。

### **141. 什么是 OpenTelemetry Collector Span 指标处理器？**
**答案：** 在导出前实时聚合分布式追踪 Span，自动生成 Prometheus RED 指标（请求数、错误率、延迟直方图）。

### **142. 什么是 Prometheus 即时查询 API（`/api/v1/query`）？**
**答案：** 在单一时间点评估 PromQL 表达式，渲染单值统计面板并评估告警规则。

### **143. 什么是 Grafana OnCall？**
**答案：** 直接集成在 Grafana 中的开源值班管理和呼叫工具，支持升级链与轮值安排。

### **144. 什么是 Alertmanager Telegram 集成？**
**答案：** 通过机器人 API 令牌，向 Telegram 群聊发送实时故障通知和恢复消息。

### **145. 什么是 OpenTelemetry HTTP 语义约定？**
**答案：** 标准属性：`http.request.method="POST"`、`http.response.status_code=200`、`url.full="https://api.company.com/v1/charge"`。

### **146. 什么是 Prometheus 数据块编码（XOR / Gorilla）？**
**答案：** 使用双差分和 XOR 位移压缩连续 float64 时间戳及样本值，实现每个样本磁盘占用 $< 1.5$ 字节。

### **147. 什么是用于性能负载测试的 Grafana K6？**
**答案：** 现代面向开发者的 JavaScript 负载测试工具，将实时测试指标输出到 Prometheus 和 Grafana。

### **148. 什么是 Alertmanager 自动恢复？**
**答案：** Prometheus 在可配置间隔（`resolve_timeout: 5m`）内不再发送触发告警后，自动向通知渠道发送 `[RESOLVED]` 通知。

### **149. 什么是 OpenTelemetry Collector 路由处理器？**
**答案：** 根据传入 Span 属性或 HTTP 请求头，将遥测批次动态路由至不同后端导出器。

### **150. 什么是 Prometheus 指标重标签操作 `hashmod`？**
**答案：** 对标签值计算 MD5 哈希后取模，将抓取目标分配到多个 Prometheus 实例，实现水平扩展。

### **151. 什么是 Grafana Loki 多行日志解析？**
**答案：** 使用 Promtail 或 Fluent Bit 的 `multiline` 阶段正则模式，将多行 Java/Python 堆栈合并为单个日志事件。

### **152. 什么是 Alertmanager MS Teams 集成？**
**答案：** 向 Microsoft Teams Webhook 频道发送结构化故障消息卡片。

### **153. 什么是 OpenTelemetry Collector Prometheus 接收器？**
**答案：** 在 OTel Collector 内复用 Prometheus 抓取配置，从 Kubernetes Pod 和端点拉取指标。

### **154. 什么是 Prometheus 即时向量比较（`> bool`）？**
**答案：** 对每个序列，比较成立返回 `1`，否则返回 `0`，而非过滤向量。

### **155. 什么是用于前端可观测性的 Grafana Faro？**
**答案：** 开源 JavaScript RUM SDK，捕获真实浏览器 Web 性能核心指标、错误和 Trace，直接发送至 OTel Collector。

### **156. 什么是 Alertmanager 抑制规则目标匹配器？**
**答案：** 匹配源告警触发时应被屏蔽的较低严重级别告警。

### **157. 什么是 OpenTelemetry Collector Kubernetes 属性处理器？**
**答案：** 查询 Kubernetes API Server，为传入遥测数据自动补充 Pod 名称、Namespace、Node 名称和 Deployment 标签。

### **158. 什么是 Prometheus 偏移修饰符（`http_requests_total offset 1w`）？**
**答案：** 将向量评估时间向后移动指定时长（例如 1 周），比较当前指标与上周基线。

### **159. 什么是 Grafana 数据链接？**
**答案：** 在看板面板上配置可点击链接，动态将时间范围和标签变量传递给其他看板或外部 URL。

### **160. 什么是 Alertmanager 路由继续匹配（`continue: true`）？**
**答案：** 允许告警继续匹配路由树中后续的同级路由，而非在首个匹配路由处停止。

### **161. 什么是 OpenTelemetry Collector OTLP gRPC 接收端口（4317）？**
**答案：** OTLP gRPC 遥测摄取的标准 IANA 端口；OTLP HTTP/protobuf 标准端口为 4318。

### **162. 什么是 Prometheus 标签连接函数（`label_join()`）？**
**答案：** 使用分隔符，将多个标签值合并为一个新标签字符串。

### **163. 什么是 Grafana 告警实例状态（`Normal`、`Pending`、`Firing`、`NoData`、`Error`）？**
**答案：**
- `Normal`：指标健康，处于阈值内。
- `Pending`：指标超过阈值，等待 `for:` 指定时长。
- `Firing`：等待时间已满，发送通知。
- `NoData`：目标查询返回零个序列。

### **164. 什么是 Alertmanager Webhook TLS 验证？**
**答案：** 向 HTTPS Webhook 端点发送故障载荷时，强制验证 TLS 证书。

### **165. OpenTelemetry TraceID 比例采样器的边界情况是什么？**
**答案：** 父 Span 被采样时，子 Span 无论比例如何都继承采样决定，防止追踪瀑布图断裂。

### **166. 什么是 Prometheus 标签替换函数（`label_replace()`）？**
**答案：** 对源标签进行正则匹配并提取子字符串，以创建或覆盖目标标签值。

### **167. 什么是 Grafana 告警执行错误处理（`Error` 与 `KeepLastState`）？**
**答案：** 决定底层数据查询超时时，告警进入 `Alerting` 状态还是保持先前状态。

### **168. 什么是 Alertmanager 抑制源匹配器？**
**答案：** 定义用于抑制较低严重级别告警的高严重级别告警的标签匹配器。

### **169. 什么是 OpenTelemetry 内存压舱物（旧机制）？**
**答案：** 在 Go 运行时分配虚拟字节切片以稳定 GC 频率，现已由 Go 原生 `GOMEMLIMIT` 替代。

### **170. 什么是 Prometheus 时间函数（`time()`）？**
**答案：** 返回当前 Unix 时间戳（秒），用于算术表达式计算经过的时长。

### **171. 什么是 Grafana 告警联系点？**
**答案：** 接收告警通知的目标位置（Slack 频道、邮箱地址、PagerDuty 密钥）。

### **172. 什么是 Alertmanager 匹配运算符（`=`、`!=`、`=~`、`!~`）？**
**答案：**
- `=`：字符串精确相等。
- `!=`：字符串不相等。
- `=~`：正则匹配。
- `!~`：正则不匹配。

### **173. 什么是 OpenTelemetry Collector 转换处理器（OTTL）？**
**答案：** OpenTelemetry 转换语言，用于在采集器流水线中修改、设置或删除遥测字段和属性。

### **174. 什么是 Prometheus 时间戳函数（`timestamp()`）？**
**答案：** 返回即时向量中每个样本的准确时间戳。

### **175. 什么是 Grafana 阈值？**
**答案：** 基于数值指标，应用于统计面板和仪表的可配置颜色阈值（绿色、橙色、红色）。

### **176. 什么是 Alertmanager 默认接收器？**
**答案：** 配置在路由树根部的备用通知渠道，接收不匹配任何子路由的告警。

### **177. 什么是 OpenTelemetry W3C Baggage 请求头（`baggage: ...`）？**
**答案：** 跨网络跳点传递逗号分隔键值对的 HTTP 请求头（`baggage: userId=alice,isRootUser=true`）。

### **178. 什么是 Prometheus 变化次数函数（`changes()`）？**
**答案：** 返回指标值在给定范围窗口内变化的次数。

### **179. 什么是 Grafana 转换？**
**答案：** 渲染前对查询结果执行客户端数据处理（连接表、重命名字段、过滤行、计算差值）。

### **180. 什么是 Alertmanager 集群 Mesh 端口（9094）？**
**答案：** Alertmanager 集群节点之间通过 Gossip 传播告警状态的默认 TCP/UDP 端口。

### **181. 什么是 OpenTelemetry Collector 健康检查扩展？**
**答案：** 暴露 `/healthz` HTTP 探针端点，让 Kubernetes 存活/就绪探针验证采集器状态。

### **182. 什么是 Prometheus 导数函数（`deriv()`）？**
**答案：** 使用简单线性回归计算时间序列每秒导数，适用于 Gauge 指标。

### **183. 什么是 Grafana 注解？**
**答案：** 叠加在看板图表上的垂直可视标记，表示部署、故障开始、混沌测试等事件。

### **184. 比较 Alertmanager 静默匹配器的精确匹配与正则匹配。**
**答案：** 静默可以按字面值或正则表达式匹配标签。

### **185. 什么是 OpenTelemetry 资源检测器？**
**答案：** 自动检测主机环境元数据（AWS EC2 实例 ID、GCP 可用区、Docker 容器 ID），附加到遥测数据。

### **186. 什么是 Prometheus Holt-Winters 函数（`holt_winters()`）？**
**答案：** 基于双指数平滑生成时间序列的平滑值，用于季节性趋势分析。

### **187. 什么是 Grafana 看板播放列表？**
**答案：** 按固定间隔自动循环展示精选看板序列，适用于网络运维中心（NOC）电视墙。

### **188. 什么是 Alertmanager 智能 HTML 邮件模板？**
**答案：** 生成响应式 HTML 邮件通知，嵌入故障图表和告警元数据。

### **189. 比较 OpenTelemetry 累计与增量时间性。**
**答案：**
- **累计：** 计数器记录启动以来的总量（Prometheus 标准）。
- **增量：** 计数器记录上次导出以来的增量（CloudWatch/Datadog 标准）。

### **190. 什么是 Prometheus 月天数函数（`days_in_month()`）？**
**答案：** 返回指定月份的天数，用于 PromQL 中的月度计费计算。

### **191. 什么是 Grafana 状态时间线面板？**
**答案：** 可视化多个 Pod 或服务器随时间的状态变化（例如绿色表示健康，红色表示错误）。

### **192. 什么是 Alertmanager Webhook 重试次数？**
**答案：** HTTP Webhook 通知发送失败并记录错误前，可配置的重试次数。

### **193. 什么是 OpenTelemetry 导出器压缩（`gzip`、`snappy` 与 `none`）？**
**答案：** 压缩传输中的载荷字节；`snappy` 在高吞吐量和低 CPU 开销之间提供最佳平衡。

### **194. 什么是 Prometheus 小时函数（`hour()`）？**
**答案：** 返回 UTC 时间中的小时（0–23），可在告警规则中将呼叫限制在工作时间。

### **195. 什么是 Grafana 火焰图面板？**
**答案：** 可视化分层性能剖析数据（Pyroscope），定位消耗最多 CPU 或内存分配的具体函数。

### **196. 什么是 Alertmanager 日志格式（`log.format=json`）？**
**答案：** 配置 Alertmanager 守护进程输出结构化 JSON 日志，供集中日志聚合。

### **197. 什么是 OpenTelemetry 日志导出器（调试导出器）？**
**答案：** 将原始遥测载荷直接输出至 stdout，用于本地开发和调试。

### **198. 什么是 Prometheus 星期函数（`day_of_week()`）？**
**答案：** 返回 UTC 时间中的星期（0=星期日，6=星期六），用于 PromQL 时间路由。

### **199. 什么是 Grafana GeoMap 面板？**
**答案：** 在三维世界地图上展示地理数据，按城市叠加客户端流量和边缘延迟。

### **200. 什么是企业可观测性成熟度模型？**
**答案：**
1. **第 1 级（被动监控）：** 基本存活探测和 CPU/RAM 静态阈值。
2. **第 2 级（主动 APM）：** 分布式追踪、结构化日志和黄金信号。
3. **第 3 级（SRE 可靠性）：** SLO、错误预算燃烧率告警和混沌演练日。
4. **第 4 级（持续可观测性）：** OpenTelemetry 关联、eBPF 持续性能剖析、自动化金丝雀指标分析和自主修复。
