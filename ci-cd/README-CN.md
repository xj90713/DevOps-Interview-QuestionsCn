# **CI/CD 与 GitOps - DevOps 面试题（200 题）**

欢迎阅读 **CI/CD 与 GitOps** 完整题库，包含 **200 道全面的面试题及详细答案**，涵盖持续集成、持续交付、GitHub Actions、GitLab CI、Jenkins、ArgoCD、Flux、Tekton、渐进式交付和供应链安全。

---

## 🟢 **第一部分：CI/CD 基础与工作流（第 1–50 题）**

### **1. 什么是 CI/CD？它解决哪些核心问题？**
**答案：** CI/CD 代表持续集成与持续交付/部署。它自动化软件的构建、测试、打包和部署，消除人工操作错误，将发布周期从数月缩短到数分钟，及早发现集成缺陷，并确保 `main` 中的代码始终可用于生产。

### **2. 什么是持续集成（CI）？**
**答案：** 开发者频繁向共享仓库提交代码（每天多次）的实践。每次提交都会触发自动构建、代码检查以及单元/集成测试，立即反馈代码健康状况。

### **3. 什么是持续交付（CD）？**
**答案：** CI 的扩展，代码会自动构建、测试并暂存为可用于生产的状态。部署到线上生产环境需要明确的人工业务审批（例如点击按钮）。

### **4. 什么是持续部署（CD）？**
**答案：** 完全自动化的发布实践，每个通过全部自动流水线测试的提交都会直接部署到生产环境，无需人工干预。

### **5. 生产级 CI/CD 流水线有哪些关键阶段？**
**答案：** 1. 源码触发（webhook），2. 静态分析与代码检查（SAST、密钥扫描），3. 构建与编译，4. 单元与集成测试，5. 制品打包与签名（Docker、SBOM、Cosign），6. 预发布部署与 DAST/E2E 测试，7. 生产环境渐进式发布（金丝雀/GitOps）。

### **6. 什么是 CI/CD 中的制品？**
**答案：** 构建流水线产出的、经过编译和打包的不可变部署单元（Docker 镜像、JAR、NPM 包、Helm chart），在不同环境间逐级晋升。

### **7. 什么是“一次构建，随处部署”原则？**
**答案：** 在 CI 中只将代码编译并打包为不可变容器/二进制文件一次，然后通过在运行时注入各环境的配置，将完全相同的二进制文件部署到开发、预发布和生产环境的架构规则。

### **8. 什么是 CI/CD 中的构建矩阵？**
**答案：** 根据操作系统（Ubuntu、macOS、Windows）和运行时版本（Node 18、20、22）的组合，启动多个并行流水线任务的配置。

### **9. 流水线缓存与制品存储有什么区别？**
**答案：** 缓存存储临时依赖（`node_modules`、Maven 缓存）以加速后续构建；制品存储长期保存输出的二进制文件和合规测试报告。

### **10. 什么是语义化版本（SemVer）？**
**答案：** 将发布版本写为 `MAJOR.MINOR.PATCH`（如 `2.4.1`），其中 MAJOR 表示破坏性变更，MINOR 表示向后兼容的功能，PATCH 表示缺陷修复。

### **11. 什么是 Conventional Commits（约定式提交）？**
**答案：** 一种结构化提交消息规范（`feat:`、`fix:`、`chore:`、`feat!:`），使自动化工具（Semantic Release）能够计算版本升级并生成变更日志。

### **12. 什么是代码检查器？为什么必须尽早运行？**
**答案：** 无需执行代码即可检查代码格式、语法错误和风格规则的静态分析工具。首先运行检查器可以在一分钟内提供反馈，并节省昂贵的构建计算时间。

### **13. 什么是 CI/CD 中的密钥脱敏？**
**答案：** 自动检测流水线日志中已登记的密钥字符串，并替换为 `***`，防止凭据意外泄露到构建日志。

### **14. 什么是 CI/CD 中的 Webhook？**
**答案：** Git 仓库（GitHub/GitLab）在事件（`push`、`pull_request_opened`）发生时向 CI 服务器发送的 HTTP POST 回调，用于立即触发流水线执行。

### **15. 什么是临时环境/预览环境？**
**答案：** 打开拉取请求时自动创建、合并或关闭后销毁的短期隔离环境，支持实时测试功能。

### **16. 什么是蓝绿部署？**
**答案：** 运行两个相同的生产环境（蓝色和绿色），线上流量指向蓝色环境，同时测试绿色环境；验证通过后，通过负载均衡器立即切换流量。

### **17. 什么是金丝雀部署？**
**答案：** 向少量真实用户（例如 5%）发布新版本，监控错误率和延迟，健康时逐步将流量提升至 100%。

### **18. 什么是暗发布？**
**答案：** 将后端代码部署到生产环境，并完全隐藏在功能开关后，在不暴露 UI 功能的情况下验证真实负载下的性能和数据库查询。

### **19. 什么是功能开关？**
**答案：** 将代码部署与功能发布解耦的条件代码分支，允许通过 API 或管理界面即时启用/禁用功能。

### **20. 什么是主干开发？**
**答案：** 开发者将小规模、频繁的提交合并到单一共享分支（`main`）的分支策略，支持持续集成和快速交付。

### **21. 什么是 GitFlow？**
**答案：** 使用长期分支（`develop`、`feature`、`release`、`hotfix`、`master`）的分支模型，通常会导致合并冲突和缓慢的交付周期。

### **22. 什么是静态应用安全测试（SAST）？**
**答案：** 在编译前扫描未编译源码中的漏洞（SQL 注入、缓冲区溢出、不安全的密码学实现）的白盒安全测试。

### **23. 什么是动态应用安全测试（DAST）？**
**答案：** 从外部攻击运行中的应用，以发现运行时漏洞、身份验证绕过和配置错误的黑盒安全测试。

### **24. 什么是软件成分分析（SCA）？**
**答案：** 对照国家漏洞数据库（NVD）扫描开源第三方依赖，查找已知 CVE。

### **25. 什么是 CI 中的变异测试？**
**答案：** 在源码中故意引入微小缺陷（变异），验证单元测试是否失败；如果仍通过，说明测试断言薄弱。

### **26. 什么是 CI/CD 中的并发控制？**
**答案：** 推送新提交时，取消拉取请求分支上已过时且仍在执行的流水线（`cancel-in-progress: true`），节省计算资源。

### **27. 什么是 GitHub 的合并队列？**
**答案：** 自动化系统，以集成的顺序队列测试拉取请求，并以前面排队 PR 的预期合并结果为基础，确保 `main` 始终不会被破坏。

### **28. 自托管 Runner 与云托管 Runner 有什么区别？**
**答案：** 云托管 Runner 是 GitHub/GitLab 完全托管的虚拟机；自托管 Runner 在私有 VPC 中运行，具有自定义硬件、GPU 和私有网络访问能力。

### **29. 什么是 Actions Runner Controller（ARC）？**
**答案：** 一种 Kubernetes operator，根据 webhook 事件在 Kubernetes 上部署并自动扩缩临时 GitHub Actions Runner Pod。

### **30. 什么是 CI/CD 中的 OIDC（OpenID Connect）？**
**答案：** 一种联合身份验证，允许 CI Runner 使用 JWT 令牌申请短期临时云凭据（AWS STS / GCP IAM），无需静态 API 密钥。

### **31. 什么是 SBOM（软件物料清单）？**
**答案：** 正式、机器可读的嵌套清单，列出软件容器或二进制文件中包含的全部软件包、库和传递依赖。

### **32. 什么是 Sigstore Cosign？**
**答案：** 使用无密钥 OIDC 令牌，对 OCI 仓库中的容器镜像进行密码学签名和验证的开源工具。

### **33. 什么是 SLSA 框架？**
**答案：** 软件制品供应链安全等级（Supply-chain Levels for Software Artifacts），一种规定构建平台隔离、不可伪造的来源证明和源码完整性标准的安全框架。

### **34. 什么是封闭构建？**
**答案：** 在无出站互联网访问的沙箱容器中执行的构建，确保所有依赖均已预先获取并进行密码学哈希校验，实现 100% 可复现。

### **35. 什么是 Docker BuildKit 层缓存？**
**答案：** 将中间容器构建层缓存在远程 OCI 仓库中，使临时 CI Runner 可以在独立构建间复用缓存层。

### **36. 什么是 SonarQube 质量门禁？**
**答案：** 强制执行代码质量阈值（例如覆盖率 $\ge 80\%$、0 个严重漏洞）的策略，不满足时阻止 PR 合并。

### **37. 什么是代码覆盖率？**
**答案：** 自动化测试套件运行时执行到的应用源码百分比（通过 JaCoCo、Istanbul、pytest-cov 等工具衡量）。

### **38. 什么是流水线即代码？**
**答案：** 在版本控制下的声明式文件（`.github/workflows/*.yml`、`.gitlab-ci.yml`、`Jenkinsfile`）中定义 CI/CD 工作流、构建步骤和目标环境。

### **39. 什么是单体仓库 CI 策略？**
**答案：** 使用路径过滤和变更依赖图工具（Turborepo、Nx、Bazel），使提交只重新构建和测试修改过的特定微服务。

### **40. 什么是拉取透传缓存？**
**答案：** 在 VPC 内本地缓存公共镜像的本地容器仓库（Harbor、AWS ECR Pull Through Cache），消除外部速率限制。

### **41. 什么是自动化金丝雀分析（ACA）？**
**答案：** 使用自动化统计遥测查询（Prometheus、Datadog），比较金丝雀版本和基线 Pod 的错误率，并在异常时触发自动回滚。

### **42. 什么是 Flagger？**
**答案：** CNCF 的 Kubernetes 渐进式交付 operator，使用 Istio、Linkerd 或 Nginx Ingress 自动进行金丝雀流量路由和指标分析。

### **43. 什么是 Argo Rollouts？**
**答案：** 提供高级部署能力（金丝雀、蓝绿、实验）和自动化指标验证的 Kubernetes 控制器。

### **44. 什么是 GitOps？**
**答案：** 以 Git 仓库作为声明式基础设施和应用部署唯一事实来源的运维模型。

### **45. 什么是 ArgoCD？**
**答案：** 面向 Kubernetes 的声明式 GitOps 持续交付工具，持续协调 Git 中的期望状态与集群实时状态。

### **46. 什么是 FluxCD？**
**答案：** 模块化、无界面的 Kubernetes GitOps 工具集，自动从 Git 仓库和 Helm chart 同步集群状态。

### **47. 什么是 Tekton？**
**答案：** Kubernetes 云原生框架，使用 Kubernetes 自定义资源定义（Tasks、Pipelines）构建灵活、无服务器的 CI/CD 执行流水线。

### **48. 什么是 Spinnaker？**
**答案：** Netflix 开发的开源多云持续交付平台，用于管理跨 AWS、GCP 和 Kubernetes 的复杂多阶段部署流水线。

### **49. 什么是 Gitleaks？**
**答案：** 快速的开源密钥扫描工具，用于 pre-commit 钩子和 CI 流水线，检测已提交的 API 密钥、令牌和私钥。

### **50. 什么是 Trivy？**
**答案：** 面向容器镜像、文件系统、Git 仓库和 Kubernetes 配置的综合漏洞扫描器。

---

## 🟡 **第二部分：深入 GitHub Actions、GitLab CI 与 Jenkins（第 51–100 题）**

### **51. 什么是 GitHub Actions 工作流？**
**答案：** 在 `.github/workflows/` 下通过 YAML 定义的自动化过程，由事件（`push`、`pull_request`、`schedule`）触发的一个或多个任务组成。

### **52. GitHub Actions 的 Job 与 Step 有什么区别？**
**答案：** Job 是在同一 Runner 环境上依次执行的一组步骤。Step 是单独的任务（运行 shell 脚本或 action）。多个 Job 默认并行运行。

### **53. 什么是 GitHub Actions 的可复用工作流？**
**答案：** 由 `workflow_call` 触发的工作流，可由其他仓库调用，以强制执行组织范围内标准化的合规和部署流水线。

### **54. 什么是 GitHub Actions 的复合 Action？**
**答案：** 自定义 action（`action.yml`），将多个 shell 命令和 action 步骤打包为任务中的一个可复用步骤。

### **55. 如何在 GitHub Actions 的任务之间共享文件？**
**答案：** 由于各任务运行于独立虚拟机，必须在任务 A 中使用 `actions/upload-artifact` 上传制品，再在任务 B 中使用 `actions/download-artifact` 下载。

### **56. 如何在 GitHub Actions 中配置 AWS OIDC？**
**答案：** 设置 `permissions: { id-token: write, contents: read }`，然后使用带有 `role-to-assume` 的 `aws-actions/configure-aws-credentials@v4`，将 GitHub JWT 换取临时 AWS IAM 凭据。

### **57. 什么是 GitHub Actions 中的 `needs`？**
**答案：** 定义顺序任务依赖的属性（例如 `needs: [build, test]` 确保部署任务只在构建和测试均成功后运行）。

### **58. 什么是 GitHub Actions 矩阵构建中的 `fail-fast`？**
**答案：** `strategy:` 下的布尔设置。如果为 `true`（默认），任何一个任务失败时 GitHub 都会取消全部正在运行的矩阵任务。设置 `fail-fast: false` 可让所有矩阵变体运行结束。

### **59. 什么是 GitHub Actions 环境与保护规则？**
**答案：** 配置了必需审核者、等待计时器和分支保护规则的部署目标（如 `production`），必须先获批准，部署任务才能执行。

### **60. 如何安全地向可复用工作流传递密钥？**
**答案：** 在调用方工作流中使用 `secrets: inherit` 传递其全部密钥，或通过 `secrets: { DB_PASSWORD: ${{ secrets.DB_PASS }} }` 显式传递特定密钥。

### **61. 什么是 `.gitlab-ci.yml` 架构？**
**答案：** 定义阶段、任务、脚本和制品处理的声明式配置文件，原生集成于 GitLab 仓库和容器仓库。

### **62. 什么是 GitLab CI 阶段？**
**答案：** 顺序执行块（例如 `stages: [build, test, deploy]`）。同一阶段内的全部任务并发运行；只有当前阶段的所有任务成功后，下一阶段才开始。

### **63. 什么是 GitLab CI 的 `rules` 关键字？**
**答案：** 强大的条件语法，根据分支名、提交消息、文件变更或流水线变量决定是否将任务加入流水线。

### **64. 什么是 GitLab Runner？**
**答案：** 执行 `.gitlab-ci.yml` 中定义的流水线任务的开源应用，支持 Docker、Kubernetes、SSH 和 Shell 执行器。

### **65. 什么是 GitLab Auto DevOps？**
**答案：** 预配置的 CI/CD 流水线模板，可自动检测编程语言、构建容器镜像、执行安全测试并部署到 Kubernetes，无需手工编写流水线。

### **66. 什么是声明式 Jenkinsfile？**
**答案：** 结构化、经过语法检查的流水线格式（`pipeline { agent any; stages { ... } }`），内置环境、参数和构建后操作指令。

### **67. 什么是脚本式 Jenkinsfile？**
**答案：** 基于 Groovy 的过程式流水线格式（`node { ... }`），提供不受限制的编程灵活性，但维护复杂度更高。

### **68. 什么是 Jenkins 配置即代码（JCasC）？**
**答案：** 在存于 Git 的声明式 YAML 文件中定义整个 Jenkins 控制器配置（插件、安全域、凭据、节点设置）。

### **69. 什么是 Jenkins Kubernetes 插件？**
**答案：** 允许 Jenkins 控制器在 Kubernetes 集群中动态创建临时代理 Pod 执行构建任务的插件，任务完成后立即终止 Pod。

### **70. 什么是 Jenkins 共享库？**
**答案：** 集中存储可复用 Groovy 代码和流水线步骤的 Git 仓库，可在多个独立 Jenkinsfile 中导入和执行。

### **71. 如何防止凭据泄露到 Jenkins 日志？**
**答案：** 使用 `withCredentials([string(credentialsId: '...', variable: 'API_TOKEN')]) { ... }`，自动在控制台日志中对密钥值脱敏。

### **72. 什么是 Jenkins 多分支流水线？**
**答案：** 一种 Jenkins 任务类型，自动扫描 Git 仓库，为每个检测到 `Jenkinsfile` 的分支创建流水线任务，并删除已合并分支的任务。

### **73. 什么是 Jenkins 中的 Blue Ocean？**
**答案：** Jenkins 的现代可视化用户界面，用于展示复杂的多阶段流水线执行情况和故障点。

### **74. GitLab CI 的 `cache` 与 `artifacts` 有什么区别？**
**答案：** `cache` 跨流水线缓存项目依赖，以加速后续运行；`artifacts` 是在同一流水线的顺序阶段之间传递的文件。

### **75. 什么是 GitHub Actions 的 `hashFiles()` 函数？**
**答案：** 计算匹配文件的 MD5/SHA256 哈希（例如 `hashFiles('**/package-lock.json')`），用作动态缓存键，在锁文件变化时使依赖缓存失效。

### **76. 什么是 GitHub Actions 的 `workflow_dispatch`？**
**答案：** 允许用户通过 GitHub 界面或 API 手动触发工作流的事件触发器，支持自定义输入参数。

### **77. 什么是 GitHub Actions 的 `repository_dispatch`？**
**答案：** HTTP webhook 触发器，允许外部系统（例如第三方 webhook、自定义微服务）通过 JSON 载荷触发 GitHub Actions 工作流。

### **78. 如何实时调试 GitHub Actions 工作流？**
**答案：** 设置仓库密钥 `ACTIONS_RUNNER_DEBUG=true` 和 `ACTIONS_STEP_DEBUG=true`，启用 Runner 诊断日志，或使用 `tmate` 等工具进行交互式 SSH 调试。

### **79. 什么是 Jenkins 蓝绿部署插件？**
**答案：** 编排蓝绿环境之间的负载均衡器目标组切换或 DNS 记录更新的插件或自定义流水线脚本。

### **80. 什么是 GitLab CI DAG（有向无环图）流水线？**
**答案：** 使用 GitLab CI 中的 `needs` 关键字，让任务在特定前置任务完成后立即开始，不受阶段顺序限制。

### **81. 什么是 GitHub Actions 并发组？**
**答案：** 命名分组（`concurrency: ${{ github.workflow }}-${{ github.ref }}`），限制工作流并发执行，对多余运行排队或取消。

### **82. 如何在 GitLab CI 中实现自动化语义化发布？**
**答案：** 在发布阶段运行 `semantic-release` NPM 包，分析提交消息、创建 Git 标签、生成发布说明并发布软件包。

### **83. 什么是 Jenkins 流水线的 `post` 部分？**
**答案：** 在流水线或阶段结束时执行的指令（`always`、`success`、`failure`、`unstable`、`cleanup`），用于发送 Slack 告警或清理工作区磁盘。

### **84. Jenkins Agent 与 Controller 有什么区别？**
**答案：** Controller 管理 Web 界面、解析流水线脚本并调度构建；Agent 是执行实际构建步骤的工作实例。

### **85. 如何保护 Jenkins Controller 免受恶意 Agent 攻击？**
**答案：** 启用 Agent-to-Controller 访问控制，禁用通过 remoting 的 CLI 访问，并在具有最小宿主机权限的隔离临时容器中运行构建 Agent。

### **86. 什么是 GitHub Actions 的 `step-security/harden-runner`？**
**答案：** 一种安全 action，监控 GitHub Runner 的出站网络流量，阻止 DNS 数据外泄，并检测 CI 执行期间的文件篡改。

### **87. 什么是 GitHub Actions 复合 Action 的 `using: "composite"`？**
**答案：** `action.yml` 中的声明，表示该 action 使用复合步骤构建，而非 Docker 容器或 JavaScript 运行时。

### **88. 什么是 GitLab CI 的 Include 关键字？**
**答案：** 允许流水线模块化并导入外部 YAML 文件的指令（`include:local`、`include:file`、`include:remote`、`include:template`）。

### **89. GitHub Actions 的 `runner.temp` 与 `runner.workspace` 有什么区别？**
**答案：** `runner.temp` 是任务完成后清空的隔离临时目录；`runner.workspace` 是克隆仓库的目录。

### **90. 如何在 GitLab CI 中安全管理 Docker-in-Docker（dind）？**
**答案：** 使用无 root 权限的 Docker 或启用 TLS 的 Docker 守护进程（`DOCKER_TLS_CERTDIR="/certs"`），或改用 **Kaniko** 等无守护进程构建工具。

### **91. 什么是 Kaniko？为什么在 Kubernetes 中构建容器时更倾向于使用它？**
**答案：** Google 的开源工具，在 Kubernetes Pod 内根据 Dockerfile 构建容器镜像，**无需 Docker 守护进程或宿主机 root 特权访问**。

### **92. 什么是 Buildah？**
**答案：** 无需后台容器守护进程或 root 权限即可构建 OCI 容器镜像的命令行工具。

### **93. 什么是 GitHub Actions 令牌（`GITHUB_TOKEN`）？**
**答案：** 为每次工作流运行自动生成的短期密钥令牌，其权限范围由 `permissions:` 块定义。

### **94. 什么是 GitHub Actions 最小权限设置？**
**答案：** 在工作流顶部显式定义 `permissions: { contents: read, id-token: write }`，覆盖权限过宽的默认仓库设置。

### **95. 如何在 GitHub Actions 中运行计划 cron 任务？**
**答案：** 使用 `schedule` 触发器：`on: schedule: - cron: '0 2 * * *'`（每天 UTC 凌晨 2:00 运行）。

### **96. 什么是 GitLab CI 环境变量层级？**
**答案：** 变量按以下优先级解析：项目变量 $>$ 组变量 $>$ 实例变量 $>$ 流水线变量 $>$ YAML 变量。

### **97. 什么是 Jenkins 流水线语法生成器？**
**答案：** 内置 Web 工具（`/pipeline-syntax`），为特定插件和步骤生成准确的 Groovy 代码片段。

### **98. 什么是 CI 中的 SonarQube Scanner？**
**答案：** 执行静态代码分析、向 SonarQube 服务器上传 AST 报告并等待质量门禁 webhook 评估的 CLI 工具。

### **99. 什么是 GitLab Review Apps？**
**答案：** GitLab CI 中按分支自动创建的临时动态环境，直接集成到合并请求审核页面。

### **100. 什么是 GitHub Actions 的 `continue-on-error`？**
**答案：** 步骤级属性，防止非关键步骤（例如实验性代码检查器）返回非零退出码时导致任务失败。

---

## 🔴 **第三部分：GitOps、渐进式交付与供应链安全（第 101–200 题）**

### **101. 什么是 GitOps？**
**答案：** 以 Git 仓库作为声明式基础设施和应用部署的唯一事实来源，使用自动化拉取式协调 operator 的运维模型。

### **102. GitOps（OpenGitOps）的四项原则是什么？**
**答案：** 1. 声明式期望状态，2. 在 Git 中版本化、不可变地存储，3. 由集群内代理自动拉取，4. 持续协调并自动纠正漂移。

### **103. 什么是 ArgoCD？**
**答案：** 面向 Kubernetes 的声明式 GitOps 持续交付 operator，持续监控 Git 仓库并将集群实时状态与期望状态同步。

### **104. 什么是 ArgoCD Application CRD？**
**答案：** Kubernetes 自定义资源，定义应用的源仓库、路径、目标集群、目标命名空间和同步策略。

### **105. 什么是 ArgoCD ApplicationSet？**
**答案：** 一种控制器，通过 List、Cluster、Git Directory 或 Matrix 生成器，自动生成多个 ArgoCD `Application` 资源并跨集群部署。

### **106. 什么是 ArgoCD 同步波次？**
**答案：** 控制同步期间 Kubernetes 资源确切数字执行顺序的注解（`argocd.argoproj.io/sync-wave: "1"`），较小/负数先应用。

### **107. 什么是 ArgoCD 同步阶段？**
**答案：** PreSync $\rightarrow$ Sync $\rightarrow$ PostSync $\rightarrow$ SyncFail。允许在更新应用部署前运行前置任务（数据库迁移）。

### **108. 什么是 ArgoCD 自动同步与自愈？**
**答案：** 自动同步将新的 Git 提交自动应用到集群；自愈检测集群中的带外手工修改，并将其覆盖回 Git 唯一事实来源定义的状态。

### **109. 什么是 ArgoCD Prune？**
**答案：** 自动同步设置，当 Git 中相应清单文件被删除时，也从集群删除对应 Kubernetes 资源。

### **110. 什么是 FluxCD？**
**答案：** 一组实现 GitOps 的 Kubernetes 持续交付与渐进式交付控制器（Source Controller、Kustomize Controller、Helm Controller）。

### **111. 什么是 FluxCD Kustomization CRD？**
**答案：** 定义将 Git 仓库中的 Kustomize 覆盖层应用到目标 Kubernetes 集群的流水线资源，具有健康检查和自动回滚功能。

### **112. 什么是 FluxCD HelmRelease？**
**答案：** 管理 Helm chart 发布生命周期的声明式资源，自动从 OCI 或 HTTP 仓库拉取 chart 并协调配置值。

### **113. 什么是渐进式交付？**
**答案：** 结合金丝雀部署、流量路由、功能开关和自动化指标分析的高级持续交付方式，最大限度缩小发布影响范围。

### **114. 什么是 Argo Rollouts？**
**答案：** 使用 `Rollout` CRD 替代标准 Deployment 的 Kubernetes operator，协调金丝雀流量拆分和自动化指标分析。

### **115. 什么是 Argo Rollouts 的 AnalysisTemplate？**
**答案：** 声明式模板，定义渐进式发布期间用于评估金丝雀健康状况的 Prometheus、Datadog 或 CloudWatch 查询。

### **116. 什么是 Flagger？**
**答案：** 渐进式交付 operator，使用服务网格（Istio、Linkerd）和 Ingress 控制器，在 Kubernetes 上自动进行金丝雀发布、A/B 测试和蓝绿部署。

### **117. 什么是软件供应链安全？**
**答案：** 在整个软件开发生命周期中，防范未授权修改、恶意依赖注入和构建系统被攻陷。

### **118. 什么是 SLSA 框架（1–3 级）？**
**答案：** 1 级：生成来源证明的脚本化构建；2 级：具有源码完整性保障的托管构建服务；3 级：隔离、临时、封闭的构建平台，具有密码学签名且不可伪造的来源证明。

### **119. 什么是使用 Sigstore Cosign 的无密钥签名？**
**答案：** 使用短期 OIDC 令牌换取 Fulcio 的 X.509 证书，为容器镜像签名，并将签名记录在 Rekor 透明日志中。

### **120. 什么是 Sigstore 中的 Rekor？**
**答案：** 不可变、可检测篡改且仅追加的透明日志，记录已签名制品的元数据和来源证明。

### **121. 什么是 Sigstore 中的 Fulcio？**
**答案：** 免费的公共证书颁发机构，签发绑定 OpenID Connect 身份（例如 GitHub Actions 工作流）的短期（10 分钟）X.509 证书。

### **122. 什么是 Syft？**
**答案：** 开源 CLI 工具和库，从容器镜像、文件系统和归档中生成 CycloneDX 和 SPDX 格式的软件物料清单（SBOM）。

### **123. 什么是 Grype？**
**答案：** 专门扫描容器镜像和 SBOM 文件中已知安全漏洞的开源漏洞扫描器。

### **124. 什么是 In-Toto？**
**答案：** 通过密码学验证软件供应链完整性的框架，确保从提交到构建再到打包的每个步骤都由获授权的参与者执行。

### **125. 什么是 Kyverno 镜像验证？**
**答案：** 一种准入策略规则，在允许 Pod 调度到 Kubernetes 之前，对照 Sigstore Cosign 验证容器镜像的密码学签名。

### **126. 什么是 Bitnami Sealed Secrets？**
**答案：** GitOps 密钥管理工具，密钥在客户端用公钥加密并提交到 Git，由集群内持有私钥的控制器解密。

### **127. 什么是 External Secrets Operator（ESO）？**
**答案：** Kubernetes operator，将企业密钥库（AWS Secrets Manager、HashiCorp Vault、Azure Key Vault）中的密钥同步为原生 Kubernetes `Secret` 资源。

### **128. 什么是 HashiCorp Vault Agent Sidecar Injector？**
**答案：** Kubernetes 变更 webhook，将 Vault agent 容器注入应用 Pod，动态获取密钥并渲染到内存卷。

### **129. 什么是面向 Terraform 的 Atlantis？**
**答案：** 开源应用，通过 GitHub/GitLab 拉取请求评论直接执行 `terraform plan` 和 `terraform apply`，并自动进行状态锁定。

### **130. 什么是 Spacelift？**
**答案：** 专用于基础设施即代码（Terraform、OpenTofu、Pulumi、CloudFormation、Kubernetes）的 CI/CD 管理平台，通过 OPA 强制执行策略。

### **131. 什么是 GitHub Actions Runner Controller（ARC）自动扩缩容？**
**答案：** 根据 GitHub API 指标（`workflow_job` 队列深度），将 Runner Pod 从 0 动态扩缩至数百个实例。

### **132. 什么是临时 Runner 安全？**
**答案：** 自托管 Runner Pod/虚拟机完成单个任务后立即销毁，防止横向移动、凭据窃取和状态污染。

### **133. 什么是 Snyk？**
**答案：** 商业开发者安全平台，扫描源码（SAST）、依赖（SCA）、容器镜像和 IaC 模板中的安全漏洞。

### **134. 什么是 SonarQube？**
**答案：** 持续代码质量平台，评估代码覆盖率、重复度、复杂度、代码异味和安全漏洞。

### **135. 什么是 CI/CD 中的 OWASP ZAP？**
**答案：** 开源 Web 应用安全扫描器，在 CI 流水线中执行自动化动态应用安全测试（DAST）。

### **136. 什么是 Checkov？**
**答案：** IaC 静态分析工具，扫描 Terraform、Kubernetes 清单、Helm chart 和 Dockerfile 中的安全配置错误。

### **137. 什么是 tfsec？**
**答案：** 快速的 Terraform 代码静态安全分析扫描器，目前已集成到 Trivy。

### **138. 什么是 Infracost？**
**答案：** FinOps 工具，在拉取请求中解析 Terraform 代码，合并前计算对每月云成本的影响。

### **139. 什么是 GitOps 中的 Kustomize？**
**答案：** 无模板配置管理器，在基础配置上使用声明式覆盖层（开发、预发布、生产）定制 Kubernetes YAML 清单。

### **140. 什么是 GitOps 中的 Helm？**
**答案：** Kubernetes 包管理器，将相关清单打包为可复用 Chart，通过 `values.yaml` 文件参数化。

### **141. 什么是 Helmfile？**
**答案：** 声明式规范，按依赖顺序将多个 Helm chart 部署到多个 Kubernetes 集群。

### **142. 什么是 Tekton Pipelines？**
**答案：** Kubernetes 原生 CRD，定义在临时 Pod 内顺序或并行执行的 Task 有向无环图（DAG）。

### **143. 什么是 Spinnaker 自动化金丝雀分析（Kayenta）？**
**答案：** 自动化统计分析引擎，随时间比较金丝雀指标和基线指标，自动作出晋升决策。

### **144. 什么是 CI/CD 中的 Chaos Mesh？**
**答案：** 在 CI 流水线执行期间，向预发布环境自动注入网络延迟、Pod 故障和磁盘压力，验证韧性。

### **145. 什么是 Semantic Release？**
**答案：** 自动化工具，分析提交消息以确定下一个 SemVer 版本，生成变更日志、创建 Git 标签并发布版本。

### **146. 什么是 Release Please？**
**答案：** Google 工具，根据约定式提交历史生成包含更新后的变更日志和版本升级的发布 PR。

### **147. 什么是 Dependabot / Renovate？**
**答案：** 自动化依赖更新机器人，扫描仓库清单、检查新软件包版本，并自动创建附带变更日志摘要的 PR。

### **148. 什么是 Renovate Bot？**
**答案：** 高度可配置的多平台依赖更新工具，支持自动合并非破坏性安全补丁。

### **149. 什么是拉取请求构建任务？**
**答案：** PR 创建或更新时触发的自动 CI 任务，编译代码、运行测试，并将状态检查结果回报给 PR。

### **150. 什么是 GitOps 不同步状态？**
**答案：** Kubernetes 集群资源的实时状态与 Git 中存储的声明式配置不一致的状态。

### **151. 什么是 GitOps 漂移纠正？**
**答案：** 自动将集群中未经授权的带外手工修改覆盖回 Git 中声明的版本。

### **152. 什么是 ArgoCD PreSync 钩子？**
**答案：** 在应用任何其他部署资源前执行的 Kubernetes 资源（Job），通常用于数据库模式迁移。

### **153. 什么是 ArgoCD PostSync 钩子？**
**答案：** 仅当所有部署资源在集群中成功达到健康状态后执行的脚本或通知 Job。

### **154. 什么是 ArgoCD SyncFail 钩子？**
**答案：** ArgoCD 同步操作失败时执行的修复 Job。

### **155. 什么是密钥脱敏绕过风险？**
**答案：** 如果密钥经 base64 编码或拆分为多个字符串，CI 引擎无法匹配密钥字符串，就会以明文输出。

### **156. 什么是 CI 中的 Git Credential Helper？**
**答案：** 允许 CI/CD Runner 使用短期 OAuth 令牌而非硬编码密码向远程 Git 仓库验证身份的实用工具。

### **157. 什么是 GitHub Actions 可复用工作流继承？**
**答案：** 使用 `secrets: inherit` 将调用方工作流的全部密钥和上下文传递给可复用工作流。

### **158. 什么是容器层压缩合并？**
**答案：** 将容器全部中间构建层合并为单层，以减小镜像大小并丢弃临时文件。

### **159. 什么是多架构容器构建？**
**答案：** 使用 Docker `buildx`，从单个 Dockerfile 为多种 CPU 架构（`linux/amd64`、`linux/arm64`）编译容器镜像。

### **160. 什么是 OCI（开放容器倡议）？**
**答案：** 采用开放治理的行业标准，定义容器镜像格式（Image Spec）和运行时（Runtime Spec）规范。

### **161. 什么是 Cosign 证明？**
**答案：** 对元数据谓词（SBOM、测试结果、漏洞扫描报告）进行密码学签名，并附加到仓库中的容器镜像。

### **162. Kyverno ClusterPolicy 与 Policy 有什么区别？**
**答案：** `ClusterPolicy` 适用于整个集群的全部资源；`Policy` 严格限定在单个命名空间。

### **163. 什么是 OPA Gatekeeper ConstraintTemplate？**
**答案：** 定义策略声明式 Rego 逻辑的自定义资源，由 `Constraint` CRD 实例化。

### **164. 什么是持续集成反馈循环？**
**答案：** 从开发者推送提交到收到自动化测试结果的时间；必须 $< 10$ 分钟，以保持较高开发速度。

### **165. 什么是单体仓库增量构建？**
**答案：** 使用缓存的编译输出，使修改一个文件时仅重新编译该文件及其直接依赖方。

### **166. 什么是 Bazel？**
**答案：** Google 开发的快速、可扩展、多语言构建系统，强制采用封闭且可复现的构建，并大量使用缓存。

### **167. 什么是 Turborepo？**
**答案：** 面向 JavaScript/TypeScript 单体仓库的高性能构建系统，远程缓存构建和测试执行输出。

### **168. 什么是 Nx？**
**答案：** 面向单体仓库的智能、可扩展构建框架，具有高级依赖图可视化和分布式任务执行能力。

### **169. 什么是 Git Pre-Commit 钩子？**
**答案：** 在 `git commit` 运行前自动执行的客户端脚本，用于本地代码检查、文件格式化和检查已提交密钥。

### **170. 什么是 `pre-commit` 框架？**
**答案：** 通过声明式 `.pre-commit-config.yaml` 文件管理和维护 pre-commit 钩子的多语言包管理器。

### **171. 什么是主干开发中的功能开关生命周期？**
**答案：** 1. 创建开关 $\rightarrow$ 2. 在开关后实现逻辑 $\rightarrow$ 3. 合并到 `main` $\rightarrow$ 4. 在生产环境启用开关 $\rightarrow$ 5. 清理开关条件代码。

### **172. 暗发布与影子流量有什么区别？**
**答案：** 暗发布部署后端代码而不更改 UI；影子流量复制线上入站 HTTP 流量，并向新版本重放。

### **173. 什么是制品来源证明文档？**
**答案：** 经过密码学签名的元数据，准确记录谁构建了制品、基于哪个提交 SHA、在哪个 CI Runner 上以及使用了哪些构建参数。

### **174. 什么是 CycloneDX？**
**答案：** OWASP 支持的轻量级软件物料清单（SBOM）标准，面向应用安全和漏洞分析。

### **175. 什么是 SPDX？**
**答案：** 传递软件物料清单数据的开放标准（ISO/IEC 5962:2021），包含组件、许可证和版权信息。

### **176. 什么是漏洞可利用性交换（VEX）？**
**答案：** SBOM 的机器可读配套文档，声明依赖中的特定 CVE 在应用上下文中是否实际可被利用。

### **177. 什么是供应链安全 SLSA 来源证明？**
**答案：** 构建步骤中生成的 in-toto 证明，认证源仓库、提交和构建环境。

### **178. 什么是 Docker Content Trust（DCT）？**
**答案：** 旧版 Docker 功能，使用 Notary 和数字签名验证特定镜像标签的完整性和发布者。

### **179. 什么是流水线死锁？**
**答案：** 两个或多个流水线任务无限等待相互依赖的资源或锁的状态（例如任务 A 持有锁 1 等待任务 B，而任务 B 持有锁 2 等待任务 A）。

### **180. 什么是 CI/CD 流水线影响范围？**
**答案：** CI/CD 系统被攻陷时可能造成的最大损害（通过拉取式 GitOps 和临时 Runner 缓解）。

### **181. 什么是 Argo Rollouts 自动回滚？**
**答案：** AnalysisTemplate 指标越界时，自动中止金丝雀部署并将流量恢复到稳定版 Pod。

### **182. 什么是金丝雀步骤权重？**
**答案：** 渐进式发布特定阶段中，分配给金丝雀版本的总流量百分比（例如 `setWeight: 20`）。

### **183. 什么是 Flagger 指标模板？**
**答案：** 定义金丝雀分析期间检查的 Prometheus PromQL 查询（例如错误率 $< 1\%$、延迟 $< 500\text{ms}$）的自定义资源。

### **184. 什么是蓝绿切换延迟？**
**答案：** 负载均衡器或 DNS 将路由规则从蓝色更新为绿色所需的时间；使用 Kubernetes Service 时，可在不到一秒内完成。

### **185. 什么是流水线并发锁？**
**答案：** 限制每个目标环境一次只能执行一条部署流水线，防止并发重叠的状态修改。

### **186. 什么是 GitOps 同步窗口？**
**答案：** ArgoCD 中计划的维护窗口，在特定时段允许或禁止自动同步（例如周末阻止生产同步）。

### **187. 什么是 ArgoCD SSO（单点登录）？**
**答案：** 通过 OIDC 或 SAML 将 ArgoCD 与企业身份提供商（Okta、Azure AD、GitHub）集成，实施基于角色的访问控制。

### **188. 什么是 FluxCD Source Controller？**
**答案：** 专用 Flux 控制器，监视 Git 仓库、Helm chart 和 S3 存储桶的变更，并为其他控制器生成制品归档。

### **189. 什么是 FluxCD Kustomize Controller？**
**答案：** Flux 控制器，从 Source Controller 获取制品，通过 Kustomize 生成 Kubernetes 清单并应用到集群。

### **190. 什么是 FluxCD Notification Controller？**
**答案：** Flux 控制器，处理来自 Git 提供商的入站 webhook，并向 Slack、MS Teams 和 Discord 发送出站事件通知。

### **191. 什么是 Tekton PipelineRun？**
**答案：** 在 Kubernetes 集群中实例化并执行 `Pipeline` 的自定义资源，绑定具体参数和工作区。

### **192. 什么是 Tekton TaskRun？**
**答案：** 在由顺序容器步骤组成的 Kubernetes Pod 中实例化并执行单个 `Task` 的自定义资源。

### **193. 什么是 GitLab CI 的矩阵任务？**
**答案：** 在 `.gitlab-ci.yml` 中使用 `parallel: matrix:` 关键字，根据已定义变量并发运行多个任务变体。

### **194. 什么是流水线 Secret Store CSI 驱动？**
**答案：** 将企业密钥库中的密钥以内存文件形式直接挂载到 Kubernetes Pod，无需持久化为 Kubernetes Secret 对象。

### **195. 什么是 CI/CD 中的零停机数据库迁移顺序？**
**答案：** 1. 添加可空列（扩展），2. 部署同时写入新旧列的应用，3. 回填数据，4. 部署读取新列的应用，5. 删除旧列（收缩）。

### **196. 内置与外置 CI 插件有什么区别？**
**答案：** 内置插件直接编译进 CI 核心引擎；外置插件是在运行时动态下载的外部社区 action。

### **197. 什么是 GitHub Actions 的 Action 固定？**
**答案：** 将第三方 action 固定到完整提交 SHA（`uses: actions/setup-node@60edb5...`），而非可变标签（`@v4`），防范供应链攻击。

### **198. 什么是使用 Kaniko 的封闭容器构建？**
**答案：** 在未挂载宿主机 Docker socket 的隔离 Pod 内执行容器镜像构建，并直接推送到 OCI 仓库。

### **199. 什么是流水线不稳定率？**
**答案：** 因测试不稳定或网络超时而非实际代码缺陷导致失败的流水线运行百分比，会削弱开发者信任。

### **200. 什么是渐进式交付自动化指标门禁？**
**答案：** 金丝雀部署期间评估实时 Prometheus 黄金信号遥测数据，无需人工干预即可自主晋升或中止发布。
