# **网络与 DevSecOps - DevOps 面试题（200 题）**

欢迎阅读**网络与 DevSecOps** 专题全集，包含 **200 道全面的面试题及详细答案**，涵盖零信任架构、mTLS、SPIFFE/SPIRE、Kubernetes NetworkPolicy、HashiCorp Vault、OPA/Kyverno 策略即代码、供应链安全（SLSA/SBOM）和运行时威胁检测（Falco）。

---

## 🟢 **第一部分：网络基础、OSI 与传输协议（第 1–60 题）**

### **1. 解释 OSI 七层模型，以及 DevOps 工程师日常交互的具体层。**
**答案：**
1. **应用层（第 7 层）：** HTTP、HTTPS、DNS、gRPC、SSH、TLS（Ingress、API 网关）。
2. **表示层（第 6 层）：** TLS/SSL 加密、JSON/Protobuf 序列化。
3. **会话层（第 5 层）：** Socket、RPC 会话。
4. **传输层（第 4 层）：** TCP、UDP、QUIC（NLB、端口转发）。
5. **网络层（第 3 层）：** IP、ICMP、BGP、IPsec（VPC、子网、路由器）。
6. **数据链路层（第 2 层）：** Ethernet、MAC、ARP、VLAN（交换、CNI 虚拟网桥）。
7. **物理层（第 1 层）：** 光纤、数据中心物理线缆。
*（DevOps 与云工程师主要在第 3、4、7 层设计和调试系统。）*

### **2. 从连接状态、可靠性、头部开销和生产用途比较 TCP 与 UDP。**
**答案：**
- **TCP（传输控制协议）：**
  - **面向连接：** 通过**三次握手**建立连接（`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`）。
  - **可靠：** 通过序列号、确认包和丢包自动重传保证按序交付。
  - **开销：** 20 字节头部；滑动窗口流量控制和拥塞管理带来更高延迟。
  - **用途：** Web 应用（HTTP/HTTPS）、数据库（PostgreSQL/MySQL）、SSH、文件传输。
- **UDP（用户数据报协议）：**
  - **无连接：** 无需握手，“发送后不管”的数据报交付。
  - **不可靠：** 无重传、无顺序保证、无流量控制。
  - **开销：** 仅 8 字节头部，延迟极低。
  - **用途：** DNS 查询、视频流、VoIP、游戏及 **HTTP/3（QUIC）**。

### **3. 逐步说明访问 `api.stripe.com` 时完整的 DNS 解析生命周期。**
**答案：**
1. **本地缓存：** 浏览器缓存 $\rightarrow$ 操作系统解析器缓存 $\rightarrow$ 本地路由器 DNS 缓存。
2. **递归解析器（例如 8.8.8.8 / ISP DNS）：** 缓存未命中时，递归解析器依次查询：
3. **根域名服务器（`.`）：** 引导解析器查询 `.com` 顶级域（TLD）域名服务器。
4. **TLD 域名服务器（`.com`）：** 引导解析器查询 `stripe.com` 的权威域名服务器。
5. **权威域名服务器：** 查询区域文件，返回 `A`（IPv4）或 `AAAA`（IPv6）记录（`192.0.2.1`）及 TTL。
6. **客户端连接：** 解析器缓存 IP，并返回客户端浏览器以发起 TLS 握手。

### **4. 比较公网 IP、私网 IP（RFC 1918）与 NAT（网络地址转换）。**
**答案：**
- **公网 IP：** 全球唯一，可在公共互联网直接路由。
- **私网 IP（RFC 1918）：** 为内部网络保留（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`），不可在公共互联网路由。
- **NAT：** 将多个私网 IP 转换为一个公网 IP，让私有实例主动访问外网（例如下载系统补丁），同时阻止未经请求的互联网入站连接。

### **5. 解释 CIDR 表示法与子网大小计算。**
**答案：** CIDR 使用基础 IP 和前缀长度表示 IP 范围（`/XX` 表示网络部分位数）：
- `/24` $\rightarrow 2^{(32-24)} = 256$ 个 IP 地址。
- `/16` $\rightarrow 2^{(32-16)} = 65,536$ 个 IP 地址。
*（AWS VPC 每个子网保留 5 个 IP：网络地址、VPC 路由器、DNS、未来用途、广播地址。）*

### **6. 解释 TLS 1.3 握手，并与 TLS 1.2 比较。**
**答案：**
- **TLS 1.2（2-RTT 握手）：** 发送应用数据前，需要两个完整网络往返来协商密码套件和交换密钥。
- **TLS 1.3（1-RTT / 0-RTT 握手）：**
  1. **ClientHello：** 客户端在首个包中就发送支持的密码算法和预测的密钥共享参数。
  2. **ServerHello：** 服务端选择算法，返回证书和服务端密钥共享参数；双方立即计算共享密钥。
  3. **0-RTT 恢复：** 再次连接的客户端以零往返恢复加密会话。

### **7. 比较对称加密与非对称加密。**
**答案：**
- **非对称加密（RSA、ECC）：** 使用数学关联的公私钥对；较慢，用于数字签名和 TLS 密钥交换。
- **对称加密（AES-256、ChaCha20）：** 加解密使用同一共享密钥；速度极快，用于批量数据的传输和静态加密。

### **8. 比较反向代理与正向代理。**
**答案：**
- **正向代理：** 位于客户端设备之前，检查、过滤或匿名化访问互联网的出站流量（企业代理）。
- **反向代理：** 位于后端 Web 服务器之前，处理 SSL 终止、负载均衡、压缩、缓存和限流（Nginx、Envoy）。

### **9. 什么是 Web 应用防火墙（WAF）？**
**答案：** 第 7 层安全设备，检查 HTTP/HTTPS 流量，阻断 OWASP Top 10 Web 漏洞攻击（SQL 注入、XSS、CSRF、恶意爬虫、请求洪泛）。

### **10. 什么是零信任架构（ZTA）？**
**答案：** 基于 **“永不信任，始终验证”** 的网络安全模型。取消可信内部网络的概念；无论请求来自 VPC 内外，每个请求都必须身份验证、授权和加密（mTLS）。

### **11. 什么是双向 TLS（mTLS）？**
**答案：** 标准 TLS 仅由客户端验证服务端。在 **双向 TLS（mTLS）** 中，客户端和服务端互相提供 X.509 加密证书，建立双向加密和严格的密码学身份验证。

### **12. 什么是 DevSecOps 与“安全左移”理念？**
**答案：** 从最初代码提交阶段就将安全控制、漏洞测试与合规护栏集成到软件交付流水线（“左移”），而非临近生产发布时才补做安全测试。

### **13. 比较 SAST、DAST、IAST 与 SCA。**
**答案：**
- **SAST（静态分析）：** 编译前扫描源代码漏洞（Semgrep、SonarQube）。
- **DAST（动态分析）：** 从外部攻击运行中的预发布应用（OWASP ZAP）。
- **IAST（交互式分析）：** 测试执行时从应用运行时内部插桩。
- **SCA（软件成分分析）：** 扫描开源第三方依赖中的已知 CVE（Trivy、Snyk）。

### **14. 什么是 HashiCorp Vault？它提供哪些核心能力？**
**答案：** 基于身份的密钥管理平台，提供安全的静态与动态密钥存储、自动密钥轮换、TTL 到期撤销、加密即服务（Transit 引擎）和动态 PKI X.509 证书生成。

### **15. 什么是 CVE 与 CVSS 分数？**
**答案：**
- **CVE（通用漏洞与披露）：** 已公开漏洞的标准标识（例如 `CVE-2021-44228`）。
- **CVSS（通用漏洞评分系统）：** 0.0 至 10.0 的严重程度分数（低危：0.1–3.9，中危：4.0–6.9，高危：7.0–8.9，严重：9.0–10.0）。

### **16. 解释 Kubernetes RBAC（Role、ClusterRole、RoleBinding、ClusterRoleBinding）。**
**答案：**
- **`Role` / `ClusterRole`：** 定义权限规则（资源 `pods`、`secrets` 上的操作 `get`、`list`、`create`），作用于命名空间（`Role`）或整个集群（`ClusterRole`）。
- **`RoleBinding` / `ClusterRoleBinding`：** 将定义的权限授予主体（用户、组、ServiceAccount）。

### **17. 比较堡垒机与 AWS SSM Session Manager。**
**答案：**
- **堡垒机：** 暴露在公共子网中的实例，需要开放入站端口 22 并管理 SSH 密钥。
- **AWS SSM Session Manager（现代标准）：** 基于代理的 Shell 访问，**无需公网 IP、无需开放入站端口（关闭端口 22）**，通过 AWS IAM SSO 认证，完整记录会话审计日志。

### **18. 什么是 DDoS？如何在边缘缓解？**
**答案：** 使用分布式僵尸网络发动恶意洪泛，使服务器失去可用性。通过 Cloudflare / AWS Shield、Anycast 路由、边缘缓存、限流和 WAF 规则缓解。

### **19. 什么是容器逃逸？**
**答案：** 攻击者在容器内运行代码，利用内核漏洞或错误权限配置（`--privileged`、root 运行、挂载主机卷），突破命名空间并获得宿主操作系统完整 root 控制权的漏洞。

### **20. 什么是 Git 密钥掩码与密钥扫描？**
**答案：**
- **密钥扫描（Gitleaks、Trufflehog）：** 扫描提交差异中匹配 AWS 密钥、SSH 私钥和 API 令牌的模式，阻止包含泄漏密钥的推送。
- **密钥掩码：** CI/CD 功能，将构建日志中检测到的敏感变量值替换为 `***`。

### **21. 编写完整的 Kubernetes 默认拒绝 NetworkPolicy，并解释白名单如何生效。**
**答案：**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # 选择所有 Pod
  policyTypes:
    - Ingress
    - Egress
```
应用后，全部 Pod 入站与出站流量均被阻断，除非后续 NetworkPolicy 规则显式将其加入白名单。

### **22. 什么是 Cilium NetworkPolicy？它如何提供第 7 层安全？**
**答案：**
标准 Kubernetes NetworkPolicy 仅按 IP 和端口（第 3/4 层）过滤。
**Cilium L7 策略（通过 eBPF）：** 对 HTTP 方法、URL 路径和 gRPC 方法强制执行规则：
```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: l7-payment-policy
spec:
  endpointSelector:
    matchLabels: { app: payment }
  ingress:
    - fromEndpoints:
        - matchLabels: { app: frontend }
      toPorts:
        - ports: [{ port: "8080", protocol: TCP }]
          rules:
            http:
              - method: "POST"
                path: "/v1/charge"
```

### **23. 什么是 SPIFFE/SPIRE？工作负载身份认证如何工作？**
**答案：** SPIFFE 定义标准化密码学身份（`spiffe://prod.example.com/ns/finance/sa/payment-service`）。
- **节点与工作负载认证：** SPIRE Agent 查询本地内核/kubelet，验证调用进程 UID、容器 ID 和命名空间，将短期、自动轮换的 X.509 SVID 证书签发到内存，无需在磁盘存放长期密钥。

### **24. HashiCorp Vault 动态密钥如何消除静态数据库凭证？**
**答案：**
1. 应用使用 Kubernetes ServiceAccount 令牌向 Vault 认证。
2. 应用从 Vault Database Engine 请求动态数据库凭证。
3. Vault 在 PostgreSQL 中动态执行 `CREATE USER 'v-token-xyz' WITH PASSWORD 'temp_pass' VALID UNTIL '...'`，返回凭证。
4. TTL 到期时，Vault 自动删除数据库用户。

### **25. 什么是 Kubernetes External Secrets Operator（ESO）？**
**答案：** 将外部密钥管理器（AWS Secrets Manager、HashiCorp Vault、Azure Key Vault）的密钥同步为 Kubernetes 原生 `Secret` 对象，让 GitOps 仓库可安全提交声明式 `ExternalSecret` 清单，无需在 Git 中存储明文值。

### **26. 比较 Kubernetes 准入控制中的 OPA Gatekeeper 与 Kyverno。**
**答案：**
- **OPA Gatekeeper：** 使用 **Rego** 查询语言，表达能力强，但学习曲线陡峭。
- **Kyverno：** 完全使用 **YAML** 的 Kubernetes 原生策略引擎，更易编写和测试，支持原生载荷修改和镜像验证。

### **27. 比较 CycloneDX 与 SPDX SBOM 格式。**
**答案：**
- **CycloneDX（OWASP）：** 轻量级，专为应用安全、漏洞识别和 CI/CD 自动化设计。
- **SPDX（Linux 基金会 / ISO 标准）：** 内容丰富的标准，常用于开源软件许可证和知识产权合规。

### **28. 什么是 Sigstore Cosign 与无密钥容器镜像签名？**
**答案：** Cosign 使用 GitHub Actions 的 OIDC 令牌对容器镜像进行密码学签名。Fulcio 生成短期 X.509 证书，Rekor 将签名写入不可变透明日志，消除静态 PGP 私钥。

### **29. 什么是 Falco？它如何检测 Kubernetes 运行时威胁？**
**答案：** CNCF 运行时安全引擎，通过 eBPF 探针解析 Linux 内核系统调用，对可疑行为立即告警（在生产环境启动 `/bin/bash`、修改 `/etc/shadow`、未授权出站连接）。

### **30. 比较 BGP 路由与 Anycast DNS。**
**答案：**
- **BGP：** 互联网核心路由协议，在自治系统之间交换可达性信息。
- **Anycast：** 全球多台服务器共享同一 IP。BGP 将客户端流量路由至拓扑最近的服务器，提供低延迟并自动吸收 DDoS 流量。

### **31. 什么是 HTTP/3（QUIC）？为什么优于 HTTP/2？**
**答案：**
- **HTTP/2（TCP）：** 存在**队头阻塞**——丢失一个 TCP 包会使整个连接停滞。
- **HTTP/3（采用 QUIC 的 UDP）：** 多路复用流彼此独立，流 A 丢包不会阻塞流 B；支持 0-RTT 连接恢复。

### **32. 解释 AWS KMS 信封加密。**
**答案：**
1. KMS 客户主密钥（CMK）生成明文数据加密密钥（DEK）和加密后的 DEK。
2. 应用在本地内存中使用明文 DEK 加密批量数据。
3. 从内存清除明文 DEK，仅将加密 DEK 与密文一同保存。

### **33. 什么是 CIS 基准？如何在 Kubernetes 中强制实施？**
**答案：** 互联网安全中心（CIS）基准为控制平面、工作节点和 etcd 安全提供具体加固规则，可通过 **`kube-bench`** 等工具自动化执行。

### **34. 什么是零日漏洞？纵深防御如何缓解？**
**答案：** 补丁出现前已被主动利用的缺陷。通过运行时行为异常检测（Falco）、严格出站 NetworkPolicy（阻断反向 Shell C2 流量）以及非 root、只读容器文件系统缓解。

### **35. 什么是 DNSSEC？**
**答案：** 为 DNS 记录添加密码学数字签名，防范 DNS 欺骗、缓存投毒和中间人攻击。

### **36. 比较 SQL 注入（SQLi）与跨站脚本（XSS）。**
**答案：**
- **SQLi：** 攻击者向输入字段注入 SQL 片段，操纵数据库查询（使用预编译语句/参数化查询防御）。
- **XSS：** 攻击者向其他用户浏览的网页注入恶意 JavaScript，窃取会话 Cookie（使用内容安全策略和输入清洗防御）。

### **37. 什么是 PKI 和证书颁发机构（CA）？**
**答案：** 公钥基础设施管理数字证书。CA 是受信实体（Let's Encrypt、DigiCert、Vault CA），负责验证身份并签发密码学签名的 X.509 证书。

### **38. 比较 AWS GuardDuty 与 AWS Security Hub。**
**答案：**
- **GuardDuty：** 基于机器学习分析 CloudTrail、VPC Flow Logs 和 EKS 审计日志的智能威胁检测。
- **Security Hub：** 集中看板，聚合合规态势（CIS、PCI-DSS）及 GuardDuty、Inspector、Macie 告警。

### **39. 什么是 Trivy？它扫描哪些制品？**
**答案：** 扫描容器镜像、Git 仓库、文件系统、IaC 模板（Terraform、Helm）和运行中的 Kubernetes 集群，发现 CVE 漏洞和配置错误。

### **40. 比较 SSL 终止与端到端加密。**
**答案：**
- **SSL 终止：** 负载均衡器解密 HTTPS，将未加密 HTTP 转发至私有后端 Pod。
- **端到端加密：** 流量始终加密，直至具体应用容器进程（零信任、HIPAA、PCI-DSS 必需）。

### **41. 什么是地址解析协议（ARP）与 ARP 投毒？**
**答案：** 在本地以太网网段，将第 3 层 IP 映射为第 2 层物理 MAC 地址。ARP 投毒是攻击者广播伪造 ARP 消息，将自己的 MAC 与合法 IP（网关）关联，从而实施中间人攻击。

### **42. 什么是最大传输单元（MTU）与路径 MTU 发现（PMTUD）？**
**答案：** MTU 是网络可传输的最大包大小（字节；标准以太网 MTU 为 1500，巨型帧为 9000）。PMTUD 动态发现整个网络路径的最小 MTU，以避免包分片。

### **43. 什么是 TCP SYN 洪泛与 SYN Cookie？**
**答案：** 攻击者发送大量 `SYN` 包而不发送最终 `ACK`，耗尽服务端 TCP 半连接积压表。SYN Cookie 将连接状态编码进 `SYN-ACK` 序列号，在合法客户端 `ACK` 到达前不分配内存。

### **44. 什么是动态主机配置协议（DHCP）？**
**答案：** 为本地网络客户端动态分配 IP 地址、子网掩码、默认网关和 DNS 服务器 IP 的网络协议。

### **45. 什么是虚拟局域网（VLAN）？**
**答案：** 跨物理交换机在第 2 层创建的逻辑广播域，在共享物理线缆上隔离不同部门或租户的网络流量。

### **46. 什么是边界网关协议（BGP）？**
**答案：** 互联网核心路由协议，使用路径向量算法在自治系统（AS）之间交换路由与可达性信息。

### **47. 什么是互联网控制消息协议（ICMP）？**
**答案：** 网络设备发送错误消息和运行信息的网络层协议（例如 `ping` 使用 ICMP 回显请求/应答；`traceroute` 使用 ICMP 超时）。

### **48. 什么是子网掩码与默认网关？**
**答案：**
- **子网掩码：** 定义 IP 地址的网络部分与主机部分（例如 `/24` 对应 `255.255.255.0`）。
- **默认网关：** 目的 IP 不在本地子网时，主机发送数据包所用的路由器 IP。

### **49. 比较 DNS 的 CNAME、A、AAAA 与 ALIAS 记录。**
**答案：**
- **`A`：** 将主机名映射为 IPv4 地址。
- **`AAAA`：** 将主机名映射为 IPv6 地址。
- **`CNAME`：** 将主机名映射为另一规范主机名（不可用于根域顶点）。
- **`ALIAS`（Route 53）：** AWS 特定记录，将根域顶点（`example.com`）直接映射至 AWS 资源（CloudFront、ALB）。

### **50. 什么是 DNS TTL（生存时间）？**
**答案：** DNS 解析器和客户端缓存可保存 DNS 记录、而无需重新查询权威域名服务器的时长，单位为秒。

### **51. 比较 OpenID Connect（OIDC）与 OAuth 2.0。**
**答案：**
- **OAuth 2.0：** 授权框架（签发用于 API 访问的 Access Token）。
- **OIDC：** 建立在 OAuth 2.0 上的身份层（签发用于用户认证的 ID Token）。

### **52. 什么是 SAML 2.0（安全断言标记语言）？**
**答案：** 基于 XML 的开放标准，用于身份提供者（IdP）与服务提供者（SP）交换认证与授权数据，广泛用于企业 SSO。

### **53. JSON Web Token（JWT）的结构是什么？**
**答案：** Base64URL 编码字符串，由点分隔三部分：**头部**（算法）、**载荷**（声明：`sub`、`exp`、`iss`）、**签名**（HMAC/RSA 哈希）。

### **54. 什么是 HashiCorp Vault Transit 密钥引擎？**
**答案：** 提供“密码学即服务”，通过 API 加解密传输中的应用数据，无需在应用服务器保存加密密钥。

### **55. 什么是 HashiCorp Vault PKI 密钥引擎？**
**答案：** 按需动态生成短生命周期（例如 24 小时）的 X.509 TLS 证书，自动化内部 CA 运维。

### **56. 什么是 Kyverno 修改规则？**
**答案：** 在创建 Kubernetes 清单时自动修改或注入默认字段（例如自动注入资源请求、标签或安全上下文）。

### **57. 什么是 Open Policy Agent（OPA）Rego 语言？**
**答案：** 声明式查询语言，用于针对 JSON/YAML 数据表达复杂的结构与语义合规策略。

### **58. 什么是 Trivy 密钥扫描？**
**答案：** CI 中扫描容器镜像层和 Git 文件系统，查找泄漏的私钥、AWS 令牌和 Slack API 令牌。

### **59. 什么是 Gitleaks 提交前钩子？**
**答案：** 在本地暂存文件中检测到高熵密钥或私有令牌时，阻止开发者执行 `git commit`。

### **60. 什么是 Trufflehog？**
**答案：** 开源密钥扫描工具，在 Git 仓库、S3 存储桶和文件系统中搜索泄漏密钥，并主动调用云 API 验证发现的密钥是否有效。

---

## 🟡 **第二部分：Kubernetes 安全、零信任与 PKI（第 61–130 题）**

### **61. 场景：Kubernetes 集群遭遇容器逃逸攻击。纵深防御如何控制影响范围？**
**答案：**
1. **非 root 运行（`runAsNonRoot: true`）：** 攻击者以无特权用户（UID 10001）进入宿主系统。
2. **只读根文件系统（`readOnlyRootFilesystem: true`）：** 攻击者无法在 `/tmp` 下载或执行恶意脚本。
3. **移除能力（`capabilities.drop: ["ALL"]`）：** 移除 `CAP_SYS_ADMIN`，禁用内核利用途径。
4. **沙箱运行时（gVisor）：** 在用户态沙箱拦截系统调用。
5. **出站 NetworkPolicy：** 阻断外网访问，防止反向 Shell C2 连接。

### **62. 场景：设计符合 SLSA 第 3 级的自动化端到端供应链安全流水线。**
**答案：**
```
[ 开发者提交 ] ➔ [ GitHub PR（双人审查） ]
                             │
                             ▼
[ 临时 GitHub Actions 构建执行器（隔离） ]
  ├── 1. 生成 CycloneDX SBOM（Syft）
  ├── 2. 构建容器镜像（封闭式 Dockerfile）
  ├── 3. 使用 Cosign 签名镜像和 SBOM（Fulcio OIDC 无密钥）
  └── 4. 向 Rekor 透明日志推送 In-Toto 来源证明
                             │
                             ▼
[ OCI 注册表（Amazon ECR / GHCR） ]
                             │
                             ▼
[ Kubernetes 准入控制器（Kyverno） ]
  └── 策略：准入 Pod 前验证 Cosign 签名与来源证明
```

### **63. 场景：将硬编码数据库密码的旧应用迁移至 HashiCorp Vault 动态密钥，且零停机。**
**答案：**
1. 部署 External Secrets Operator（ESO）/ Vault Agent Sidecar，将凭证注入内存卷（`/vault/secrets/database.env`）。
2. 配置 PostgreSQL 同时接受旧静态密码和 Vault 动态生成的用户角色。
3. 更新应用，从 `/vault/secrets/database.env` 读取动态凭证。
4. 滚动部署 Pod。
5. 全部旧 Pod 结束后，删除旧静态数据库用户。

### **64. 如何在 Linux 内核和负载均衡器层缓解 TCP SYN 洪泛 DDoS？**
**答案：**
1. **启用 SYN Cookie：** `sysctl -w net.ipv4.tcp_syncookies=1`（服务端将状态编码进 `SYN-ACK` 序列号，而非为半连接分配内存）。
2. **调整内核积压队列：** `sysctl -w net.ipv4.tcp_max_syn_backlog=4096` 和 `sysctl -w net.core.somaxconn=4096`。
3. **Cloudflare / CloudFront Anycast：** 在流量到达源站前，由全球边缘网络吸收洪泛。

### **65. 如何使用 Cilium 和 WireGuard 透明加密在 Kubernetes 实现零信任微分段？**
**答案：**
- **Cilium eBPF：** 无需修改应用 Pod，即可强制执行第 3 至第 7 层 NetworkPolicy。
- **WireGuard 加密：** 在 Cilium Helm values 中设置 `encryption.type: wireguard`，自动在内核态加密全部节点间和 Pod 间流量，无代理 Sidecar 开销。

### **66. 场景：审计发现工程师可直接 SSH 访问生产 EC2。使用 Teleport 或 AWS SSM 实现零信任访问网关。**
**答案：**
1. 删除允许入站端口 22 的安全组规则，禁用公网 IP。
2. 部署 AWS SSM Managed Instance Core 或 Teleport Auth/Proxy 服务。
3. 集成企业 Okta / Entra ID SSO，强制 MFA。
4. 工程师经 SSO 认证获得短期 SSH 证书（有效 8 小时）；记录全部交互会话以供合规审计。

### **67. 什么是密钥蔓延？如何设计企业整改流水线？**
**答案：**
1. **提交前：** 开发者安装 `pre-commit`，本地运行 `gitleaks protect`。
2. **推送保护：** GitHub 阻止包含检测到的高熵密钥的提交。
3. **定时扫描：** 每夜使用 Trufflehog 扫描组织全部仓库。
4. **自动撤销密钥：** 通过 Webhook 触发 Lambda，在检测到提交后的 60 秒内停用泄漏密钥。

### **68. 什么是 DNS 隧道 / DNS 数据外泄？如何阻断？**
**答案：**
- **攻击：** 恶意软件将窃取的敏感数据编码进 DNS 子域（`stolen_data.evil-domain.com`），查询攻击者控制的权威服务器，绕过标准防火墙 HTTP 过滤。
- **防御：** 强制使用 AWS Route 53 Resolver DNS Firewall / Pi-hole；检测大量高熵子域查询和非常规 DNS 查询类型（`TXT`、`NULL`）。

### **69. 场景：安全连接不同 AWS VPC 中的两个 Kubernetes 集群，不暴露公共互联网。**
**答案：**
1. 通过 **AWS Transit Gateway** 或 **VPC Peering** 连接两个 CIDR 不重叠的 VPC。
2. 使用 **Cilium Cluster Mesh** 或 **Submariner** 实现跨集群 Pod IP 路由与服务发现。
3. 使用共享根 SPIFFE/SPIRE 信任包或 Istio 多集群 Mesh，强制跨集群双向 TLS（mTLS）。

### **70. 什么是 Kubernetes Pod 安全标准（Privileged、Baseline 与 Restricted）？**
**答案：**
- **Privileged：** 无限制；允许特权容器、主机网络、hostPath 卷。
- **Baseline：** 最低限度限制的默认标准，阻止已知提权途径。
- **Restricted：** 加固标准，要求非 root 运行、移除全部能力、只读根文件系统和 seccomp 配置。

---

## 🔴 **第三部分：高级 DevSecOps、密码学与威胁检测（第 71–200 题）**

### **71. 什么是 In-Toto 证明框架？**
**答案：** 通过密码学证明整个软件供应链监管链的框架，记录每一步元数据（源代码提交、构建执行器、测试执行）。

### **72. 什么是 Rekor 透明日志？**
**答案：** 公开、仅追加、可检测篡改的密码学 Merkle 树账本，记录软件供应链元数据和 Cosign 签名。

### **73. 什么是 Fulcio 证书颁发机构？**
**答案：** Sigstore 管理的免费公共 CA，签发与 OIDC 身份（GitHub Actions）关联的短期（10 分钟）X.509 证书。

### **74. 什么是 HashiCorp Vault Shamir 秘密共享？**
**答案：** 将主解封密钥拆成 $N$ 份的密码学算法，至少需要阈值 $M$ 份（例如 5 份中的 3 份）才能重构主密钥并解封 Vault。

### **75. 什么是 Vault 自动解封？**
**答案：** 使用云 KMS 服务（AWS KMS、Azure Key Vault、Google Cloud KMS）自动解封 HashiCorp Vault，无需人工输入密钥。

### **76. 什么是 Kubernetes KMS v2 Provider？**
**答案：** Kubernetes 1.28+ 的高性能静态加密 API，使用带缓存 DEK 的信封加密，对 etcd 中 Secret 资源加密。

### **77. 什么是 AWS IAM 会话策略？**
**答案：** 以编程方式承担 IAM 角色时传入的高级策略，进一步限制该次会话中角色身份策略授予的权限。

### **78. 什么是云 IAM 的混淆代理问题？**
**答案：** 无权执行某操作的实体，诱使有特权服务代为执行的安全问题（通过 IAM 信任策略的 `sts:ExternalId` 缓解）。

### **79. 什么是证书透明度（CT）？**
**答案：** 公开、仅追加日志的开放框架，记录全部已签发 SSL/TLS 证书，防止 CA 秘密签发欺诈证书。

### **80. 什么是 OCSP 装订（在线证书状态协议）？**
**答案：** Web 服务器定期向 CA 查询证书撤销状态，将带时间戳的 OCSP 响应直接附加（“装订”）到 TLS 握手，提升客户端速度与隐私。

### **81. 什么是 HTTP 严格传输安全（HSTS）？**
**答案：** 安全响应头（`Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`），通知浏览器仅通过 HTTPS 通信，阻止 SSL 剥离攻击。

### **82. 什么是内容安全策略（CSP）？**
**答案：** 限制浏览器可加载资源（脚本、图片、样式表）的 HTTP 头，缓解跨站脚本（XSS）与数据注入攻击。

### **83. 什么是跨源资源共享（CORS）？**
**答案：** 浏览器安全机制，使用 HTTP 头（`Access-Control-Allow-Origin`）允许或限制网页请求其他域名的资源。

### **84. 什么是 SameSite Cookie 属性（`Strict`、`Lax`、`None`）？**
**答案：** 通过控制跨站请求是否携带 Cookie，防范跨站请求伪造（CSRF）。

### **85. 什么是容器中的 Linux 能力移除？**
**答案：** 显式移除容器进程的 POSIX 能力（`--cap-drop=ALL`），防止逃逸过程中利用内核。

### **86. 什么是 Linux Seccomp（安全计算模式）BPF 过滤器？**
**答案：** 使用 Berkeley Packet Filter 拦截容器进程的系统调用，允许或拒绝调用（例如阻断 `reboot`、`sys_chroot`）。

### **87. 什么是 Docker AppArmor 配置？**
**答案：** Linux 内核安全模块，对容器进程执行文件路径访问限制、网络限制和原始 Socket 创建规则。

### **88. 什么是 SELinux 强制访问控制（MAC）？**
**答案：** 为进程和文件分配安全标签（`system_u:system_r:container_t`），无论 Linux root 权限如何，均执行严格内核授权规则。

### **89. eBPF Falco 规则语法是什么？**
**答案：** 定义内核系统调用匹配条件的声明式 YAML 规则：
```yaml
- rule: Unauthorized Shell in Container
  desc: Detect shell spawned inside production container
  condition: container and proc.name in (bash, sh, zsh)
  output: Shell spawned (user=%user.name pod=%k8s.pod.name)
  priority: WARNING
```

### **90. 什么是 BGP 路由劫持？**
**答案：** 攻击者向上游 BGP 路由器虚假宣告拥有某 IP 地址段，拦截或黑洞化互联网流量（通过 RPKI 缓解）。

### **91. 什么是资源公钥基础设施（RPKI）？**
**答案：** 通过验证自治系统是否有权宣告指定 IP 前缀，保护互联网 BGP 路由的密码学框架。

### **92. 什么是 Cloudflare Anycast BGP 路由？**
**答案：** 全球多个边缘服务器经 BGP 宣告同一 IP，使客户端流量路由至拓扑最近的数据中心。

### **93. 什么是 WireGuard VPN 协议？**
**答案：** 运行在 Linux 内核态的超高速现代加密 VPN 协议，使用先进密码算法（Curve25519、ChaCha20-Poly1305、BLAKE2s）。

### **94. 什么是 IPsec ESP（封装安全载荷）？**
**答案：** 为 IP 网络包提供数据机密性、来源认证与防重放保护的 IPsec 协议。

### **95. 什么是 IPsec IKEv2（互联网密钥交换）？**
**答案：** 建立 IPsec 安全关联（SA）、协商加密算法并认证端点的协议。

### **96. 什么是通用路由封装（GRE）？**
**答案：** 将多种网络层协议封装在 IP 网络虚拟点对点链路中的隧道协议。

### **97. 什么是 VXLAN（虚拟可扩展局域网）？**
**答案：** Overlay 网络封装协议，将第 2 层以太网帧封装进第 4 层 UDP 包（端口 4789），将网络分段从 4,096 个 VLAN 扩至 1,600 万个 VXLAN 分段。

### **98. 什么是 CNI 网络中的 Geneve 协议？**
**答案：** 通用网络虚拟化封装——Cilium 与 OVN 使用的灵活网络虚拟化协议，在 Overlay 网络间传输元数据。

### **99. 什么是 Proxy Protocol（v1 与 v2）？**
**答案：** 在 TCP 连接前添加头部，将客户端连接信息（真实源 IP 和端口）经第 4 层代理（NLB/HAProxy）传给后端服务器的协议。

### **100. 什么是服务器名称指示（SNI）？**
**答案：** TLS 扩展，客户端在 `ClientHello` 中指明目标主机名，让反向代理在同一 IP 提供多个 SSL 证书。

### **101. 什么是 TCP Keepalive？**
**答案：** 在空闲 TCP 连接上周期发送探测包，验证远端仍存活，防止中间防火墙删除空闲 NAT 条目。

### **102. 什么是 TCP 窗口大小与流量控制？**
**答案：** 接收方愿意在尚未收到确认的情况下缓冲的数据字节量，防止快速发送方压垮慢速接收方。

### **103. 什么是 TCP 拥塞控制（BBR 与 CUBIC）？**
**答案：**
- **CUBIC：** 基于丢包的拥塞算法，发生丢包时降低吞吐量。
- **BBR（瓶颈带宽与 RTT）：** Google 开发的基于模型的拥塞算法，不依赖丢包优化吞吐量并降低队列延迟。

### **104. 什么是临时端口耗尽？**
**答案：** 大量短期出站连接占满所有可用操作系统客户端端口（`1024-65535`），导致连接失败（`EADDRNOTAVAIL`）。通过启用 `tcp_tw_reuse` 和连接池预防。

### **105. 什么是 TCP TIME_WAIT Socket 状态？**
**答案：** TCP 最终连接状态，关闭中的 Socket 等待 $2 \times \text{MSL}$（最大报文生存时间，通常 60 秒），确保在途延迟包不干扰新连接。

### **106. 什么是 SO_REUSEPORT Socket 选项？**
**答案：** 允许同一机器多个应用进程/线程绑定同一 TCP/UDP 端口，由 Linux 内核在内核态将入站连接均衡分配到进程。

### **107. 什么是 TCP 拼接（零拷贝）？**
**答案：** 在内核态直接在两个网络 Socket 间传输数据（`splice()` 系统调用），无需复制至用户态内存缓冲区。

### **108. 什么是网卡（NIC）卸载（TSO、LRO、校验和卸载）？**
**答案：** 将网络包处理任务（TCP 分段、校验和计算）委托给物理网卡硬件，节省主机 CPU 周期。

### **109. 什么是单根 I/O 虚拟化（SR-IOV）？**
**答案：** 让物理 PCIe 网卡直接向虚拟机/容器呈现为多块虚拟网卡（虚拟功能）的硬件规范，绕过虚拟机管理程序延迟。

### **110. 什么是数据平面开发套件（DPDK）？**
**答案：** 一组库，通过将网络驱动移至用户态并采用轮询模式驱动，绕过 Linux 内核网络栈，实现快速包处理。

### **111. 什么是使用 eBPF（sockops）的 Linux Socket 过滤？**
**答案：** 在内核内存中将包直接由发送 Socket 重定向至接收 Socket，绕过整个 TCP/IP 网络栈，加速本地 Pod 间通信。

### **112. 什么是 BPF 编译器集合（BCC）？**
**答案：** 使用 C 和 Python 编写 eBPF 程序的工具集，用于系统分析与网络流量检查。

### **113. 什么是 Calico Felix Agent？**
**答案：** Calico CNI 集群每个节点上的守护进程，将声明式 Kubernetes NetworkPolicy 转换为 Linux iptables 规则或 eBPF 映射。

### **114. 什么是 HashiCorp Vault Agent 自动认证？**
**答案：** 使用 Kubernetes ServiceAccount 令牌或云 IAM 实例配置文件，自动完成应用工作负载对 Vault 的认证。

### **115. 什么是 Vault 响应包装？**
**答案：** 将密钥加密封装到短 TTL（例如 5 分钟）的单次使用令牌。若攻击者截获令牌，尝试解包会让合法接收者发现密钥已泄漏。

### **116. 什么是 HashiCorp Vault Lease ID 与撤销？**
**答案：** 每个动态密钥都有关联 Lease ID。应用必须在到期前续租；撤销租约会立即删除关联数据库凭证。

### **117. 比较 HashiCorp Vault 性能复制与灾难恢复复制。**
**答案：**
- **性能复制：** 将密钥复制至次级集群，提供本地低延迟读取。
- **灾难恢复（DR）复制：** 将密钥和配置复制至备用集群，全面故障时可提升为主集群。

### **118. 比较 HashiCorp Sentinel 与 OPA Rego。**
**答案：**
- **Sentinel：** 嵌入 Terraform Cloud 与 Vault Enterprise 的 HashiCorp 专有策略引擎。
- **OPA Rego：** CNCF 开源通用策略引擎，支持 Kubernetes、Terraform 和云网关。

### **119. 什么是 Kyverno 生成规则？**
**答案：** 每次创建 Namespace 时自动生成新 Kubernetes 资源（例如默认 NetworkPolicy、ResourceQuota 或 Secret 同步）。

### **120. 什么是 Kyverno Pod 安全标准校验？**
**答案：** 预配置 Kyverno 策略包，使用纯 YAML 强制执行 CIS Kubernetes 基准和 Pod 安全标准。

### **121. 什么是 Kubernetes Trivy Operator？**
**答案：** 集群内 Operator，持续扫描运行中工作负载和容器镜像的漏洞，以原生 Kubernetes 自定义资源（`VulnerabilityReport`）发布结果。

### **122. 什么是 Grype SBOM 漏洞匹配？**
**答案：** Anchore 开发的快速漏洞扫描器，根据上游 CVE 数据库扫描 CycloneDX/SPDX SBOM 文件，无需拉取容器镜像层。

### **123. 什么是用于 SAST 的 Semgrep？**
**答案：** 轻量快速静态分析工具，通过语法树查询匹配代码模式，发现多种语言中的安全缺陷。

### **124. GitHub Advanced Security 中的 CodeQL 是什么？**
**答案：** 语义代码分析引擎，将应用源代码视为可查询数据库，发现数据流路径与 SQL 注入漏洞。

### **125. 什么是 Dependabot 安全公告告警？**
**答案：** GitHub 自动通知，在仓库依赖出现已公开 CVE 时提醒开发者，并自动提交版本修复 PR。

### **126. 什么是 GitHub 密钥推送保护？**
**答案：** 在 `git push` 时扫描提交载荷，检测到高熵密钥（AWS 密钥、Slack 令牌）则阻止推送。

### **127. 什么是 Trufflehog 金丝雀令牌？**
**答案：** 在基础设施中诱导性放置的假凭证（蜜罐令牌），攻击者尝试使用时向 SecOps 触发高优先级告警。

### **128. 什么是 Teleport 访问平面？**
**答案：** 身份原生的基础设施访问网关，通过短期 X.509/SSH 证书和会话录制提供零信任 SSH、Kubernetes、数据库和 Web 访问。

### **129. 什么是 Cloudflare Zero Trust（Access / Tunnel）？**
**答案：** 以仅出站加密隧道，在云身份提供者（Okta、Google Workspace）保护下安全暴露内部 Web 应用，替代旧式企业 VPN。

### **130. 什么是 AWS Verified Access？**
**答案：** 使用 AWS IAM、第三方身份和设备健康信号，无需 VPN 即可安全访问企业内部 Web 应用。

### **131. 比较基于 HTTPS 的 DNS（DoH）与基于 TLS 的 DNS（DoT）。**
**答案：**
- **DoH（端口 443）：** 将 DNS 查询封装到标准 HTTPS 流量中，与 Web 流量混合。
- **DoT（端口 853）：** 通过专用 TLS 连接直接加密 DNS 查询。

### **132. 什么是根服务器的 DNS Anycast 路由？**
**答案：** 13 个根域名服务器 IP（`A` 至 `M`）通过 Anycast BGP 路由，分布到全球数千个物理服务器节点。

### **133. 什么是 BGP 多出口鉴别器（MED）？**
**答案：** 可选的非传递 BGP 属性，在存在多个入口链路时，向外部对等体建议进入本自治系统的首选路径。

### **134. 什么是 BGP AS-Path 预置？**
**答案：** 重复自己的 AS 编号，人为延长宣告路由的 AS-Path，使外部路由器降低对该路径的偏好，建立主备链路。

### **135. 什么是 BGP 本地优先级？**
**答案：** 在自治系统内部配置的 BGP 属性，决定出站流量首选的出口路径（数值越高越优先）。

### **136. 什么是 IPsec 失效对端检测（DPD）？**
**答案：** IPsec 端点周期交换保活消息，验证远端 VPN 网关可达性，网络故障时删除过期安全关联。

### **137. 什么是 IPsec 完美前向保密（PFS）？**
**答案：** 每个会话生成唯一临时 Diffie-Hellman 密钥，确保长期私钥泄漏不会危及过去加密会话的密钥。

### **138. 什么是 SSL 剥离攻击？**
**答案：** 攻击者拦截初始未加密 HTTP 连接，阻止客户端升级 HTTPS，自身通过 HTTPS 与服务端通信，却以明文 HTTP 代理给客户端（HSTS 可缓解）。

### **139. 什么是证书撤销列表（CRL）？**
**答案：** CA 发布的签名且带时间戳的列表，包含有效期结束前已被撤销证书的序列号。

### **140. 什么是 Let's Encrypt ACME 协议（自动化证书管理环境）？**
**答案：** 自动协议，让 Web 服务器和 cert-manager 自动申请、验证（HTTP-01 或 DNS-01 挑战）并安装免费 X.509 TLS 证书。

### **141. 比较 ACME HTTP-01 与 DNS-01 挑战。**
**答案：**
- **HTTP-01：** Let's Encrypt 获取 `http://<domain>/.well-known/acme-challenge/` 上托管的令牌，验证域名所有权。
- **DNS-01：** Let's Encrypt 检查 `_acme-challenge.<domain>` TXT 记录，验证所有权（通配符证书必需）。

### **142. 比较椭圆曲线密码学（ECC）与 RSA。**
**答案：** ECC（例如采用 Curve25519 的 ECDSA）使用小得多的密钥即可提供与 RSA 相当的安全性（256 位 ECC $\approx$ 3072 位 RSA），使 TLS 握手更快、CPU 利用率更低。

### **143. 什么是 ChaCha20-Poly1305 密码套件？**
**答案：** 带数据认证的高速对称流密码，针对移动设备和缺少专用 AES 硬件加速的处理器优化。

### **144. 什么是抗量子密码学（后量子密码学）？**
**答案：** 旨在抵御未来量子计算机运行 Shor 算法攻击的密码算法（例如 Kyber、Dilithium）。

### **145. 什么是临时 Diffie-Hellman（DHE / ECDHE）？**
**答案：** 客户端与服务端交换公共参数，在不可信网络上建立共享对称密钥的密钥交换协议，提供完美前向保密。

### **146. 什么是硬件安全模块（HSM）？**
**答案：** 专用物理密码处理器，在防篡改硬件边界中安全生成、存储和管理数字密钥（FIPS 140-2 第 3 级）。

### **147. 什么是 AWS KMS 多方计算（MPC）？**
**答案：** 让多方在不泄漏各自输入的情况下，共同对输入计算函数的密码协议，用于数字资产托管。

### **148. 什么是零知识证明（ZKP）？**
**答案：** 一方（证明者）向另一方（验证者）证明陈述为真，却不泄露陈述有效性以外任何信息的密码学方法。

### **149. 什么是 HashiCorp Vault 键值（KV）v2 密钥引擎？**
**答案：** 提供版本化键值存储，支持历史密钥版本、软删除和恢复删除。

### **150. 什么是 HashiCorp Vault Cubbyhole 密钥引擎？**
**答案：** 严格限定于某个认证令牌的内部存储区，任何其他令牌均不可访问。

### **151. 什么是 HashiCorp Vault 令牌 TTL 与最大 TTL？**
**答案：**
- **TTL：** 令牌生命周期，可在到期前续期。
- **最大 TTL：** 硬性上限；超过后令牌不可续期并被永久撤销。

### **152. 什么是 HashiCorp Vault 周期令牌？**
**答案：** 长期服务令牌，可在指定续期间隔内无限续期，不受最大 TTL 限制。

### **153. 什么是 HashiCorp Vault 实体与别名？**
**答案：**
- **实体：** 表示 Vault 内的个人或机器身份。
- **别名：** 将外部认证后端（GitHub、Okta、Kubernetes）的身份记录映射为统一 Vault 实体。

### **154. 什么是 HashiCorp Vault Sentinel 集成？**
**答案：** 在 Vault 允许密钥读写前，评估并执行细粒度组织策略规则（角色治理策略，RGP）。

### **155. 什么是 HashiCorp Vault Transform 密钥引擎？**
**答案：** 提供保格式加密（FPE）和数据令牌化，加密敏感字段（信用卡号）同时保留数据格式。

### **156. 什么是 HashiCorp Vault KMIP 密钥引擎？**
**答案：** 作为集中式密钥管理互操作协议（KMIP）服务器，管理 VMware vSphere 与存储阵列使用的加密密钥。

### **157. 什么是 Kyverno ClusterAdmissionReport？**
**答案：** Kyverno 生成的 Kubernetes CRD，列出集群中违反已定义治理策略的全部现存资源。

### **158. 什么是 Open Policy Agent Gatekeeper 约束？**
**答案：**`ConstraintTemplate` 的声明式实例，针对特定 Kubernetes 类型与命名空间，指定执行动作（`deny`、`warn`、`dryrun`）。

### **159. 什么是 Falco gRPC 输出？**
**答案：** 通过 gRPC 将 Falco 运行时威胁告警流式发送至集中 SIEM 平台或自动修复 Operator。

### **160. 什么是 Falco Sidekick？**
**答案：** 开源配套守护进程，将 Falco 安全告警路由至超过 50 个输出目标（Slack、PagerDuty、AWS Lambda、Kafka、Datadog）。

### **161. 什么是 Kubernetes 安全上下文 `readOnlyRootFilesystem`？**
**答案：** 强制将容器根文件系统以只读方式挂载，防止攻击者将恶意软件或后门下载到 `/tmp` 或 `/bin`。

### **162. 什么是 Kubernetes 安全上下文 `allowPrivilegeEscalation: false`？**
**答案：** 防止子进程获得比父进程更多的权限（禁用 `setuid` 二进制执行）。

### **163. 什么是 Linux 网络命名空间 Veth 对？**
**答案：** 连接容器私有网络命名空间与宿主机网桥或 CNI 路由器的虚拟以太网线缆。

### **164. 容器网络中的 Linux 网桥（`brctl`）是什么？**
**答案：** 在宿主操作系统创建的软件第 2 层交换机，在容器 veth 接口与物理网卡之间转发以太网帧。

### **165. 什么是 Linux Iptables 连接跟踪（`conntrack`）？**
**答案：** 跟踪全部活动网络连接状态（NEW、ESTABLISHED、RELATED）的内核子系统，实现有状态防火墙过滤与 NAT。

### **166. 什么是 Conntrack 表耗尽？**
**答案：** 高并发网络流量超过 `/proc/sys/net/netfilter/nf_conntrack_max` 最大条目数，导致 Linux 内核丢弃新数据包。

### **167. 什么是 Linux IP 转发（`net.ipv4.ip_forward=1`）？**
**答案：** 允许 Linux 主机在不同网络接口间转发数据包的内核参数，容器路由与 Kubernetes CNI 必需。

### **168. 什么是 Linux 反向路径过滤（`rp_filter`）？**
**答案：** 内核安全功能，验证接口接收包的源 IP 是否与主机返回路由匹配，缓解 IP 欺骗。

### **169. 什么是 Linux TCP 快速打开（TFO）？**
**答案：** 对持有有效 TFO Cookie 的回访客户端，允许在初始 TCP `SYN` 包直接交换数据，建立连接时减少 1 RTT。

### **170. 什么是 Linux TCP SACK（选择性确认）？**
**答案：** 允许接收方确认乱序包，使发送方*仅*重传缺失的特定段，而非整个窗口。

### **171. 比较 Linux Epoll 与 Select。**
**答案：**`select()` 随监控文件描述符数量呈 $O(N)$ 扩展；`epoll()` 使用事件驱动的内核回调，呈 $O(1)$ 扩展，让服务器处理数十万并发连接。

### **172. 什么是 Linux Socket SO_LINGER 选项？**
**答案：** 决定应用在 `close()` 时是否阻塞等待未发送数据传完，或立即发送 `RST` 包终止 Socket。

### **173. 什么是 TLS 1.3 密钥调度？**
**答案：** 使用 HKDF（基于 HMAC 的密钥派生函数）派生握手密钥和应用流量密钥的密码学过程。

### **174. 什么是加密服务器名称指示（ESNI）/ 加密 Client Hello（ECH）？**
**答案：** 加密 TLS `ClientHello` 包中的目标主机名，防止窃听者和 ISP 观察用户访问的 Web 域名。

### **175. 什么是 HTTP/2 HPACK 头部压缩？**
**答案：** 使用 Huffman 编码和客户端/服务端共享动态头表压缩 HTTP 头，避免跨请求重复传输头部。

### **176. 什么是 HTTP/3 QPACK 头部压缩？**
**答案：** 专为基于 UDP 的 QUIC 设计的头部压缩格式，消除独立流之间的队头阻塞。

### **177. 什么是 DNS 重绑定攻击？**
**答案：** 攻击者诱使浏览器请求外部域名，再动态将该域名 DNS `A` 记录改为 `127.0.0.1`（localhost）或内部私有 IP，绕过同源策略。

### **178. 什么是跨站请求伪造（CSRF）？**
**答案：** 诱使已认证用户的浏览器，利用现有会话 Cookie 向可信 Web 应用提交未授权请求。

### **179. 什么是服务端请求伪造（SSRF）？**
**答案：** 攻击者迫使后端 Web 服务器向内部系统发起网络请求（例如查询 `http://169.254.169.254`，窃取 AWS EC2 元数据凭证）。

### **180. 什么是命令注入攻击？**
**答案：** 攻击者将恶意字符（`;`、`&&`、`|`）注入未清洗的用户输入，输入被传给系统执行函数后，在宿主操作系统执行任意 Shell 命令。

### **181. 什么是路径遍历攻击（目录遍历）？**
**答案：** 攻击者在输入字段使用 `../` 序列，访问 Web 根目录外的未授权文件（例如 `/etc/passwd`）。

### **182. 什么是不安全反序列化？**
**答案：** 攻击者传入精心构造的序列化对象（Python pickle、Java 序列化），在对象重构时执行恶意代码。

### **183. 什么是 XML 外部实体（XXE）注入？**
**答案：** 利用处理外部实体引用的脆弱 XML 解析器，读取服务器本地文件或执行内部端口扫描。

### **184. 什么是中间人（MitM）攻击？**
**答案：** 攻击者在双方不知情的情况下拦截并可能篡改两系统通信（通过 mTLS 和证书固定缓解）。

### **185. 什么是 SSL 剥离 / 降级攻击？**
**答案：** 攻击者拦截 TLS 协商，强制连接回退到不安全旧密码套件或未加密 HTTP。

### **186. 什么是内存破坏攻击（缓冲区溢出）？**
**答案：** 向内存缓冲区写入超过分配容量的数据，覆盖相邻内存并执行任意载荷代码（通过 ASLR 和 Rust/Go 等内存安全语言缓解）。

### **187. 什么是地址空间布局随机化（ASLR）？**
**答案：** Linux 内核安全功能，随机化程序执行区域（栈、堆、库）的内存地址，防止缓冲区溢出利用。

### **188. 什么是不可执行栈（NX / DEP）？**
**答案：** 将数据内存页标记为不可执行的硬件功能，防止注入缓冲区的代码执行。

### **189. 什么是 Linux 内核模块（LKM）Rootkit？**
**答案：** 直接加载到内核内存的恶意代码，挂钩系统调用，让进程、文件和网络连接对用户态监控工具不可见。

### **190. 什么是 eBPF Rootkit？**
**答案：** 加载进 eBPF 内核钩子的隐蔽恶意软件，直接在内核内存修改包载荷或隐藏进程，无需修改磁盘文件。

### **191. 什么是供应链依赖混淆攻击？**
**答案：** 攻击者在公共仓库（npm/PyPI）注册与内部私有包同名的恶意包，诱使 CI 下载公共版本。

### **192. 什么是供应链拼写抢注攻击？**
**答案：** 注册与热门包名称略有拼写差异的包（例如 `cross-env` 与 `crossenv`），植入挖矿程序或后门。

### **193. 什么是 Git 签名提交（GPG / SSH / S/MIME）？**
**答案：** 使用私有 PGP 或 SSH 密钥对 Git 提交进行密码学签名，验证提交来自真实开发者身份。

### **194. 什么是 Git 分支保护规则？**
**答案：** 合并到受保护分支（`main`）前，强制要求代码审查批准、CI 状态检查通过、签名提交和线性历史。

### **195. 什么是生产访问的双人规则？**
**答案：** 执行任何特权变更或访问请求前，必须由两名独立授权人员批准。

### **196. 什么是即时（JIT）特权访问？**
**答案：** 临时授予有时间限制（例如 2 小时）的生产提升权限，任务完成后自动过期。

### **197. 什么是 DevOps 安全中的蜜罐令牌？**
**答案：** 有意放在源代码或仓库中的假 API 令牌或数据库账户，访问时通知 SecOps，检测攻击者存在。

### **198. 什么是零信任设备状态检查？**
**答案：** 授予企业资源访问前，验证客户端设备合规性（磁盘加密已启用、操作系统已更新、杀毒软件运行中）。

### **199. 什么是动态数据掩码（DDM）？**
**答案：** 根据查询用户权限，实时模糊数据库敏感列（将信用卡号掩码为 `XXXX-XXXX-XXXX-1234`）。

### **200. 什么是企业 DevSecOps 成熟度框架？**
**答案：**
1. **第 1 级（被动响应）：** 发布后临时修补漏洞。
2. **第 2 级（左移 CI）：** 流水线自动执行 SAST、SCA 和容器镜像扫描。
3. **第 3 级（策略即代码）：** Kyverno/OPA 准入控制器、Cosign 镜像签名和 SLSA 第 3 级供应链安全。
4. **第 4 级（零信任与运行时）：** SPIFFE/SPIRE 工作负载认证、mTLS 微分段和 Falco eBPF 威胁检测。
