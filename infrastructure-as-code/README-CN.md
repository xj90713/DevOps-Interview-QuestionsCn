# **基础设施即代码 (IaC) - DevOps 面试问题（200 个问题）**

欢迎来到 **基础设施即代码 (IaC)** 专题合集，其中包含 **200 个全面的面试问题和详细答案**，涵盖 Terraform、OpenTofu、Terragrunt、Crossplane、Pulumi、Ansible、状态管理、漂移检测、策略即代码和自动化测试。

---

## 🟢 **第 1 部分：IaC 基础知识和 Terraform / OpenTofu 核心（问题 1–60）**

### **1. 什么是基础设施即代码 (IaC) 以及它解决哪些核心问题？**
**答案：** 基础设施即代码 (IaC) 是使用机器可读的定义文件而不是手动控制台单击来供应、配置、管理和版本控制计算、存储和网络资源的实践。它消除了人为配置错误，消除了“雪花服务器”，加强了版本控制，并允许在几分钟内拆除和重新创建整个生产环境。

### **2. 通过具体示例比较声明式 IaC 与命令式 IaC。**
**答案：**
- **声明式（例如 Terraform、OpenTofu、Kubernetes YAML）：** 声明基础设施最终应该处于**什么状态**。引擎计算依赖关系，并执行 CRUD 操作以匹配该状态（`resource "aws_s3_bucket" "b" { ... }`）。
- **命令（例如，AWS CLI、Bash 脚本、Python Boto3）：** 指定 **如何** 通过顺序命令 (`aws s3api create-bucket ...`) 到达状态。如果没有显式的自定义幂等性逻辑，重新运行命令式脚本将会失败。

### **3. 什么是 Terraform State 以及为什么有必要？**
**答案：** Terraform 状态文件（`terraform.tfstate`）是一个 JSON 文档，将声明式 HCL 配置映射到真实云资源的 ID 和属性。它跟踪资源依赖关系，缓存元数据以提升计划生成性能，并通过状态锁协调并发执行。

### **4. 解释核心 Terraform CLI 工作流程命令。**
**答案：**
1. `terraform init`：初始化工作目录，下载provider插件/模块，并配置远程后端。
2. `terraform validate`：无需云 API 调用即可验证 HCL 文件的语法和内部一致性。
3. `terraform plan`：通过将代码与状态和实时基础设施进行比较来计算执行计划。
4. `terraform apply`：执行达到所需状态所需的更改。
5. `terraform destroy`：销毁状态文件管理的所有远程对象。

### **5. 比较 Terraform `count` 与 `for_each`。**
**答案：**
- **`count`：** 创建由整数列表 (`[0, 1, 2]`) 索引的资源。从中间删除项目会导致 Terraform 重新索引并强制重新创建所有后续资源。
- **`for_each`：** 创建以唯一的映射键或集合字符串（`["web", "api", "db"]`）为键的资源。添加或删除一项*只*影响该特定键，不会销毁其他资源。

### **6. 什么是 Terraform 模块以及它如何执行 DRY 原则？**
**答案：** 将多个共同使用的资源组织在一起的容器。模块通过输入变量和输出值封装可复用、标准化的基础设施组件（VPC、EKS 集群），避免不同环境之间出现重复代码。

### **7. 比较 Terraform 变量、局部变量和输出。**
**答案：**
- **变量 (`variable`)：** 传递到模块中以自定义行为的输入参数。
- **局部变量 (`locals`)：** 严格限制在当前模块范围内的内部可重用常量或计算表达式。
- **输出 (`output`)：** 返回模块向根模块或 CLI 标准输出公开的值。

### **8. 什么是远程后端以及为什么状态锁定是强制性的？**
**答案：** 状态文件的远程存储位置（例如，AWS S3 + DynamoDB / Terraform Cloud）。状态锁定通过确保只有一名工程师或管道可以随时执行 `apply` 来防止竞争条件和损坏的状态文件。

### **9. 什么是 OpenTofu？为什么创建它？**
**答案：** 2023 年 8 月，HashiCorp 将 Terraform 的许可证从开源 MPL 2.0 切换为商业源许可证 (BSL 1.1)。 OpenTofu 由 Linux 基金会和社区创建，作为 Terraform 的 100% 开源、向后兼容的分支。

### **10. 什么是 IaC 中的配置漂移以及如何解决它？**
**答案：** 由于手动控制台编辑导致声明的 IaC 代码与实际的实时云资源之间存在差异。通过运行自动计划漂移检测 (`terraform plan -detailed-exitcode`) 并应用代码来协调漂移来解决。

### **11. Terraform 中的 `moved` 块是什么？**
**答案：** 允许重构资源（重命名或移动到子模块中），而无需销毁和重新创建实时云资源：
```hcl
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}
```

### **12. Terraform 1.5+ 中的 `import {}` 块是什么？**
**答案：** 一个声明式块，可直接在代码中将现有云资源原生导入 Terraform 状态，并通过 `terraform plan -generate-config-out=generated.tf` 自动生成配置模板。

### **13. 什么是 Terraform 自定义先决条件和后置条件？**
**答案：** `lifecycle` 块内定义的声明式验证规则，用于在资源配置之前或之后验证断言：
```hcl
lifecycle {
  precondition {
    condition     = data.aws_ami.ubuntu.architecture == "x86_64"
    error_message = "Selected AMI must be x86_64."
  }
}
```

### **14. Terragrunt 是什么以及它解决了哪些问题？**
**答案：** Terraform/OpenTofu 的瘦包装器，提供 DRY 远程状态后端定义、自动模块依赖项执行 (`terragrunt run-all apply`) 以及用于计划评估的模拟输出。

### **15. 什么是 Terraform 动态块？**
**答案：** 从列表或映射变量动态构造可重复的嵌套配置块（例如，`aws_security_group` 内的多个 `ingress` 规则）。

### **16. 比较 `.terraform.lock.hcl` 与 `terraform.tfstate`。**
**答案：**
- **`.terraform.lock.hcl`：** 依赖锁文件记录准确的provider插件版本和加密哈希值；提交到 Git。
- **`terraform.tfstate`：** 记录实时云资源ID和属性；存储在加密的远程后端，从未提交给 Git。

### **17. 如何保护 Terraform 中的敏感值？**
**答案：** 使用 `sensitive = true` 标记变量/输出，以防止在 CLI 标准输出或 CI 日志中显示。 *警告：状态文件仍然包含纯文本敏感值，并且必须存储在具有受限 IAM 的 KMS 加密 S3 后端中。*

### **18. 什么是 Terratest？**
**答案：** Gruntwork 开发的 Go 库，通过 Terraform 提供真正的云基础设施，针对实时端点执行集成测试，并拆除资源。

### **19. 什么是 Crossplane？**
**答案：** CNCF 开源项目，将 Kubernetes 转变为通用云控制平面，允许平台团队将云资源（S3、RDS）作为 Kubernetes 自定义资源（CRD）进行管理。

### **20. 什么是 Pulumi？**
**答案：** 开源 IaC 引擎，允许使用通用编程语言（**TypeScript、Python、Go、C#**）定义云基础设施，并具有完整的 IDE 自动完成和单元测试支持。

### **21. 什么是 Ansible 以及它的无代理架构如何工作？**
**答案：** 一种开源自动化和配置管理工具，可通过标准 SSH (Linux) 或 WinRM (Windows) 连接到目标节点，而无需在受管节点上安装守护程序或代理。

### **22. 什么是 Ansible 幂等性？**
**答案：** Ansible playbook 的属性是，执行一次或多次会产生完全相同的最终状态，而不会产生意外的副作用。

### **23. 比较 Terraform 与 Ansible。**
**答案：** Terraform 使用声明式状态针对**基础设施配置**（编排 VPC、EKS、RDS）进行了优化； Ansible 针对正在运行的服务器上的**配置管理**（安装软件包、配置操作系统文件）进行了优化。

### **24. 什么是 `terraform refresh`？**
**答案：** 查询云 API 以使用真实世界的资源属性更新本地状态文件，而无需修改实时基础设施。

### **25. 什么是 Terraform 数据源？**
**答案：** 只读查询，从当前配置之外定义的外部云资源获取属性（例如，查询最新的官方 Ubuntu AMI ID）。

### **26. 什么是 `terraform taint` 与 `terraform apply -replace`？**
**答案：** `terraform taint` 是旧版； `terraform apply -replace="aws_instance.web"` 强制在一个步骤中重新创建特定资源，而无需事先修改状态。

### **27. 什么是 Terraform 工作空间？**
**答案：** 从单个工作目录 (`terraform workspace select staging`) 管理的单独状态文件。最适合临时功能分支；基于目录的布局是生产隔离的首选。

### **28. 什么是 `terraform fmt`？**
**答案：** 自动重写目录中的所有 `.tf` 文件，以符合规范的 Terraform 样式和缩进标准。

### **29. 什么是 `terraform graph`？**
**答案：** 以 DOT 格式生成所有资源依赖关系的可视化有向无环图 (DAG)，以进行 graphviz 可视化。

### **30. 什么是 Checkov？**
**答案：** 静态代码分析工具扫描 CI 管道中的 Terraform、CloudFormation 和 Kubernetes 清单，以查找安全配置错误和合规性违规。

### **31. IaC 的 tfsec / Trivy 是什么？**
**答案：** 快速静态安全扫描器，可在部署前解析 HCL 代码并标记安全风险（未加密存储、公共 S3 存储桶、开放安全组）。

### **32. 什么是 Infracost？**
**答案：** 一个 CLI 工具，用于解析 CI/CD 拉取请求中的 Terraform 代码，计算提议的基础设施更改的确切每月成本增量，并在 PR 上发布交互式细分评论。

### **33. Terraform 的 Atlantis 是什么？**
**答案：** 一个自托管应用程序，它在 PR 创建时执行 `terraform plan`、发布差异、锁定状态，并仅在授权审阅者评论 `atlantis apply` 时应用更改。

### **34. 什么是 HashiCorp 云平台 (HCP) Terraform / Terraform Cloud？**
**答案：** 一个托管协作平台，提供远程执行运行程序、集中状态锁定、私有模块注册中心、成本估算和 Sentinel 策略执行。

### **35. 什么是 Spacelift？**
**答案：** 适用于 Terraform、OpenTofu、Pulumi 和 CloudFormation 的协作基础架构编排平台，具有内置 OPA 策略实施和漂移检测。

### **36. Terraform 中的 `ignore_changes` 生命周期规则是什么？**
**答案：** 指示 Terraform 忽略由外部系统或自动缩放引起的特定资源属性的更新（例如，`lifecycle { ignore_changes = [tags, desired_capacity] }`）。

### **37. `create_before_destroy` 生命周期规则是什么？**
**答案：** 通过在销毁旧资源之前*首先*创建替换资源来反转 Terraform 的默认替换行为，从而最大限度地减少服务停机时间。

### **38. `prevent_destroy` 生命周期规则是什么？**
**答案：** 导致 Terraform 拒绝任何会破坏带注释的关键资源（例如生产数据库）的执行计划。

### **39. 什么是 Terraform provider别名？**
**答案：** 允许使用 `alias = "west"` 配置同一提供商的多个实例（例如，在单个配置中跨多个 AWS 区域或账户部署资源）。

### **40. 什么是 Terraform 变量优先级？**
**答案：** 以递增的优先级进行评估：环境变量 (`TF_VAR_name`) $\rightarrow$ `terraform.tfvars` $\rightarrow$ `terraform.tfvars.json` $\rightarrow$ `*.auto.tfvars` $\rightarrow$ CLI 标志 (`-var`)。

### **41. 什么是 `terraform state rm` 与 `terraform state mv`？**
**答案：**
- **`state rm`：** 从状态中删除资源；实时云资源**未删除**，Terraform 只是停止管理它。
- **`state mv`：** 在状态内重命名或移动资源，而不破坏或重新创建它。

### **42. 什么是 Terraform provider镜像？**
**答案：** 配置 CLI 配置 (`.terraformrc`) 以在无法访问互联网的气隙环境中从本地磁盘或私有注册中心读取预下载的provider二进制文件。

### **43. 什么是 Terraform 影响范围（爆炸半径）以及如何将其最小化？**
**答案：** 应用失败造成的最大潜在损害。通过将整体状态文件分解为分层、解耦的状态文件（网络 $\rightarrow$ 数据 $\rightarrow$ 计算 $\rightarrow$ 应用程序）来最小化。

### **44. 什么是 Ansible Playbook、角色和集合？**
**答案：**
- **Playbook：** YAML 文件将任务和配置状态映射到目标主机。
- **角色：** 将任务、处理程序、变量和模板打包在一起的可复用目录。
- **集合：** 现代打包格式，包含多个角色、自定义 Python 模块和插件。

### **45. 什么是 Ansible 主机清单（静态与动态）？**
**答案：**
- **静态：** INI/YAML 文件列出静态主机名和 IP 地址。
- **动态：** 插件查询云 API（AWS EC2、Azure）以根据标签动态发现目标实例。

### **46. 什么是 Ansible Vault？**
**答案：** 使用 AES-256 (`ansible-vault encrypt secrets.yml`) 加密敏感变量、文件或 playbook。

### **47. 什么是 OpenTofu 状态加密？**
**答案：** 原生 OpenTofu 功能允许在客户端级别使用 AES-GCM 或 AWS KMS 对状态文件和计划文件进行端到端加密，然后再传输到远程后端。

### **48. 什么是 Terraform 插件框架 (v6)？**
**答案：** 现代 Go SDK，用于编写 Terraform provider，对结构化类型、嵌套对象属性和 gRPC 协议缓冲区提供原生支持。

### **49. Crossplane 复合资源（XR）与 Claim（XRC）有什么区别？**
**答案：**
- **XRD：** 平台团队定义了抽象模式（`kind: DatabaseInstance`）。
- **Composition：** 将 XRD 绑定到具体的云资源（RDS、安全组、KMS 密钥）。
- **Claim：** 开发人员通过一份简单的 5 行 Kubernetes 清单申请数据库，无需了解 AWS 细节。

### **50. 什么是 HashiCorp Sentinel？**
**答案：** Terraform Cloud 中嵌入的专有策略即代码框架，可在应用之前强制执行合规性规则（例如，阻止非白名单 EC2 实例类型）。

### **51. 什么是 Terraform 的开放策略代理 (OPA)/Conftest？**
**答案：** 根据 CI 管道中的声明式 **Rego** 安全策略评估 JSON 格式导出的 Terraform 执行计划。

### **52. 什么是 KubeVela？**
**答案：** Kubernetes 上的现代应用程序交付平台构建在开放应用程序模型 (OAM) 之上，提供对底层基础设施的应用程序级抽象。

### **53. 什么是 Terraform `terraform_remote_state` 数据源？**
**答案：** 从单独的远程状态文件读取根输出值的数据源，从而实现基础设施层之间的松散耦合。

### **54. Terraform `templatefile()` 函数是什么？**
**答案：** 使用动态变量插值渲染外部模板文件（例如，渲染 `user_data.sh` 脚本）。

### **55. Terraform `null_resource` 与 `terraform_data` 是什么？**
**答案：**
- **`null_resource`（旧版）：** 需要下载单独的provider插件来执行本地脚本 (`local-exec`)。
- **`terraform_data`（自 1.4 起内置）：** `null_resource` 的原生替代，需要零外部提供商下载。

### **56. 什么是 `local-exec` 与 `remote-exec` 配置器？**
**答案：**
- **`local-exec`：** 在执行 Terraform 的计算机上运行本地命令。
- **`remote-exec`：** 通过 SSH/WinRM 连接到已创建的远程实例，执行 shell 命令。*最佳实践：避免使用 provisioner；使用 cloud-init 或 Ansible。*

### **57. 什么是 Terraform provider依赖锁？**
**答案：** 在 `.terraform.lock.hcl` 中记录准确的加密provider校验和，以确保所有团队成员和 CI 运行者下载相同的provider二进制文件。

### **58. 什么是 Terraform 自参考 (`self`)？**
**答案：** `provisioner` 或 `connection` 块中引用资源自身属性的对象。

### **59. 什么是 Terraform 模块注册中心？**
**答案：** 用于发现和分发版本化、可重用的 Terraform 模块的公共或私有存储库。

### **60. 什么是 `terraform force-unlock`？**
**答案：** 当之前的运行意外崩溃时，释放 DynamoDB/Consul 中卡住的远程状态锁：`terraform force-unlock <LOCK-ID>`。

---

## 🟡 **第 2 部分：高级 Terraform、OpenTofu 和 Terragrunt（问题 61–130）**

### **61. 逐步解释 `terraform plan` 的生命周期。**
**答案：**
1. 加载配置文件并构建依赖关系图（DAG）。
2. 从远程后端读取当前状态文件。
3. 刷新状态：查询云API以获取当前实时资源属性。
4. 将实时状态与声明的代码进行比较以确定 CRUD 增量（添加、更改、销毁）。
5. 输出执行计划差异。

### **62. 什么是 Terraform Graph Cycle 以及它是如何解决的？**
**答案：** 资源A依赖资源B，资源B又依赖资源A的循环依赖错误。通过分解循环引用解决（例如先创建安全组，定义`aws_security_group_rule`为独立资源）。

### **63. 如何使用 Terraform 在 Auto Scaling 组中实施零停机 AMI 更新？**
**答案：**
1. 将 `aws_launch_template` 与 `create_before_destroy = true` 一起使用。
2. 在 `aws_autoscaling_group` 中配置 `instance_refresh` 块，以在模板更新时自动编排滚动实例替换。

### **64. HCL 中的 `lookup()`、`try()` 和 `can()` 函数有什么区别？**
**答案：**
- **`lookup(map, key, default)`：** 从具有后备默认值的映射中检索值。
- **`try(expr1, expr2, ...)`：** 按顺序计算表达式，返回第一个不产生错误的表达式。
- **`can(expr)`：** 计算表达式，如果成功且没有错误，则返回 `true`，否则返回 `false`。

### **65. 什么是 OpenTofu 变量早期评估？**
**答案：** OpenTofu 的一项功能，允许在后端配置块中对变量和局部变量求值，消除后端 S3 存储桶名称的硬编码。

### **66. 什么是 Terragrunt `read_terragrunt_config()`？**
**答案：** 将帮助程序 HCL 文件导入 Terragrunt 配置中，从而允许集中共享环境变量、AWS 账户 ID 和通用标签。

### **67. 什么是 Terragrunt `dependency` 块？**
**答案：** 声明对另一个模块的依赖，自动解析远程输出并建立执行顺序（`terragrunt run-all apply`）。

### **68. Terragrunt `mock_outputs` 是什么？**
**答案：** 当上游依赖模块尚未应用时，在 `terragrunt plan` 期间提供模拟返回值，以防止计划失败。

### **69. 如何在 CI/CD 中实现自动化 Terraform 漂移检测？**
**答案：**
计划的 cron 管道执行：
```bash
terraform plan -detailed-exitcode -no-color
```
- 退出码 0：成功，无差异。
- 退出码 1：配置格式错误或 API 错误。
- 退出码 2：成功，但存在非空差异（检测到漂移 $\rightarrow$ 向 Slack 发送警报）。

### **70. 如何使用 Go 中的 Terratest 测试 Terraform 模块？**
**答案：**
```go
func TestVpcModule(t *testing.T) {
    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../modules/vpc",
        Vars: map[string]interface{}{"cidr_block": "10.0.0.0/16"},
    })
    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)
    vpcId := terraform.Output(t, terraformOptions, "vpc_id")
    assert.NotEmpty(t, vpcId)
}
```

### **71. 什么是 Rego 和 Conftest 的策略即代码？**
**答案：**
将计划导出为 JSON (`terraform show -json tfplan.binary > tfplan.json`)，然后根据 CI 中的 Rego 规则进行评估：
```rego
package main
deny[msg] {
    resource := input.resource_changes[_]
    resource.type == "aws_s3_bucket"
    not resource.change.after.server_side_encryption_configuration
    msg := "S3 buckets must have server-side encryption enabled!"
}
```

### **72. 什么是 OpenTofu provider插件签名和验证？**
**答案：** OpenTofu 在将所有下载的provider二进制文件加载到内存之前，会根据注册中心公钥验证加密 PGP 签名和 SHA256 校验和。

### **73. 什么是 Terraform 模块语义版本控制？**
**答案：** 将模块源固定到具体的 SemVer 版本（`source = "terraform-aws-modules/vpc/aws?version=5.1.0"`），防止自动应用未经测试的破坏性变更。

### **74. HCL 中的 `merge()` 和 `concat()` 有什么区别？**
**答案：**
- `merge(map1, map2)`：将两个或多个映射组合成一个映射（键被最右边的映射覆盖）。
- `concat(list1, list2)`：将两个或多个列表组合成一个顺序列表。

### **75. 什么是 Terraform 自定义provider开发？**
**答案：** 使用 HashiCorp Terraform Plugin Framework 编写自定义 Go 插件，针对内部专有 API 实现 `Create`、`Read`、`Update` 和 `Delete` 方法。

---

## 🔴 **第 3 部分：Crossplane、Pulumi、Ansible 和企业场景（问题 76–200）**

### **76. 场景：工程师误对预发布环境运行 `terraform destroy`，并中途取消。如何恢复？**
**答案：**
1. 释放任何卡住状态锁：`terraform force-unlock <LOCK-ID>`。
2. 同步状态：`terraform refresh`。
3. 生成目标恢复计划：`terraform plan -out=recovery.plan`。
4. 应用计划重新创建被破坏的资源并恢复一致性：`terraform apply recovery.plan`。

### **77. 场景：将一个包含 500 个资源的 Terraform 状态重构为 5 个解耦的状态文件，且停机时间为零。**
**答案：**
1. 备份生产状态文件。
2. 创建目标目录结构（`01-network/`、`02-database/`、`03-compute/`）。
3. 使用`terraform state mv -state=monolith.tfstate -state-out=02-database/terraform.tfstate <source> <dest>`迁移资源。
4. 在每个新目录中初始化远程 S3 后端。
5. 在每个目录中用`terraform plan`进行验证，确认**0添加，0更改，0销毁**。

### **78. 场景：手动创建包含 50TB 数据的实时生产 AWS S3 存储桶。将其置于 Terraform 管理之下，数据丢失风险为零。**
**答案：**
1. 在 HCL 中声明资源：`resource "aws_s3_bucket" "prod_data" { bucket = "company-prod-data" }`。
2. 通过 `import {}` 块导入资源（Terraform 1.5+）。
3. 运行 `terraform plan` 并协调属性，直到计划显示 **0 要添加、0 要更改、0 要销毁**。
4. 应用于绑定状态。

### **79. 在企业规模上比较 Crossplane 与 Terraform。**
**答案：**
- **Terraform：** 管道驱动的批处理执行；仅在管道运行时检测到漂移。
- **Crossplane：** Kubernetes 内部连续的控制平面循环；持续自动修复漂移并为开发人员提供原生 Kubernetes CRD 抽象。

### **80. 如何构建生产多环境 Terragrunt 存储库？**
**答案：**
```
root/
├── terragrunt.hcl               # 根配置：S3 后端 + provider 配置生成
├── environments/
│   ├── dev/
│   │   ├── vpc/terragrunt.hcl
│   │   └── eks/terragrunt.hcl   # dependencies = ["../vpc"]
│   ├── staging/
│   └── prod/
└── modules/                     # 纯 Terraform 源模块
```

### **81. 如何在 Terraform 中实现零信任机密注入而不将凭证写入磁盘？**
**答案：**
使用 **HashiCorp Vault 动态机密provider** (`data "vault_aws_access_credentials"`) 配置 Terraform。 Terraform 请求 Vault 按需生成的短期（1 小时）云凭证，从而完全消除静态密钥。

### **82. 场景：一名工程师意外地将包含数据库密码的生产 `.tfstate` 文件提交到 GitHub。完成完整的响应过程。**
**答案：**
1. **立即轮换所有机密：** 在云提供商中轮换数据库主密码、私有 TLS 密钥和 IAM 凭证。
2. **清除 Git 历史记录：** 使用 `git-filter-repo` 从所有提交、分支和标签中永久删除 `.tfstate`。强制推送清理后的历史。
3. **移至远程 S3 后端：** 使用 DynamoDB 锁定配置远程加密 S3 后端。
4. **强制预防：** 将 `*.tfstate` 添加到 `.gitignore` 并配置 GitHub 机密扫描。

### **83. 什么是 AWS EC2 的 Ansible 动态清单？**
**答案：** Ansible 插件 (`aws_ec2`)，用于查询 AWS API 以根据标签（例如 `tag:Role_webservers`）自动对托管实例进行分组，从而消除静态 IP 文件。

### **84. 什么是 Pulumi Stack？**
**答案：** Pulumi 程序的隔离的、可独立配置的实例（例如，`dev`、`staging`、`prod`），具有自己的状态和机密加密provider。

### **85. 什么是 Pulumi Crosswalk？**
**答案：** 高级库（TypeScript/Python 格式）的集合，用于实现架构良好的云基础设施最佳实践（例如，用 5 行代码创建生产 VPC）。

### **86. 什么是 Crossplane provider系列？**
**答案：** 模块化、解耦的 Crossplane provider包（例如 `provider-aws-s3`、`provider-aws-rds`）仅安装所需的特定 CRD 控制器，从而避免集群 CRD 限制。

### **87. 什么是 Crossplane 组合函数？**
**答案：** 高级 gRPC 函数（用 Go、Python 或 KCL 编写），可动态呈现静态 YAML 无法表达的复杂组合和条件。

### **88. 单元测试中的 Terraform Provider Factory 是什么？**
**答案：** 在单元测试期间模拟云提供商响应，以验证 HCL 逻辑和模块转换，而无需进行真正的云 API 调用。

### **89. 什么是 Terraform `replace_triggered_by`？**
**答案：** 生命周期属性，每当另一个指定的资源发生变化时，强制替换某个资源（例如，每当安全组发生变化时，就替换 EC2 实例）。

### **90. 什么是 OpenTofu 客户端状态加密密钥轮换？**
**答案：** 通过在 OpenTofu 配置中声明新密钥并运行 `tofu apply` 来轮换状态加密密钥，这会透明地重新加密状态文件。

### **91. 什么是 Ansible 异步操作（`async` 和 `poll`）？**
**答案：** 在后台异步运行长时间运行的任务（例如数据库备份），同时定期轮询状态。

### **92. 什么是 Ansible 处理程序？**
**答案：** 仅当收到导致 `changed` 状态的另一个任务通知时才执行的特殊任务（例如，仅当 `nginx.conf` 更改时重新启动 Nginx）。

### **93. 什么是 Ansible 串行执行 (`serial`)？**
**答案：** 跨批次服务器（例如 `serial: "20%"`）滚动执行 playbook，以执行零停机滚动更新。

### **94. 什么是 Ansible Tower / AWX？**
**答案：** 基于 Web 的 UI、REST API 和任务引擎，用于跨企业团队集中管理 Ansible playbook、主机清单、凭证和 RBAC。

### **95. Terraform `nonsensitive()` 函数是什么？**
**答案：** 当严格需要显示或传递到外部非敏感模块时，将敏感值公开为非敏感值。

### **96. 什么是 Terraform 输出 `depends_on`？**
**答案：** 在指定资源完成配置后显式排序输出评估。

### **97. 什么是 Terraform 模块嵌套最佳实践？**
**答案：** 保持模块嵌套最多 2 层（根 $\rightarrow$ 子模块）。过多的嵌套会产生脆弱的依赖关系图和难以维护的代码。

### **98. 什么是 Terraform CLI 配置 (`.terraformrc`)？**
**答案：** 开发人员工作站或 CI 运行器上的配置文件，用于管理插件缓存目录、凭据帮助程序和provider安装镜像。

### **99. 什么是 Terraform 插件缓存目录 (`TF_PLUGIN_CACHE_DIR`)？**
**答案：** 将下载的provider二进制文件跨多个目录缓存在本地磁盘上，从而节省千兆字节的带宽和几分钟的 CI 构建时间。

### **100. 什么是策略即代码的左移测试？**
**答案：** 直接在预提交钩子和 PR 构建中执行 OPA/Checkov linter，以在代码合并到 `main` 之前捕获合规性违规行为。

### **101. 什么是 Terraform JSON 语法 (`*.tf.json`)？**
**答案：** 允许使用标准 JSON 而不是 HCL 编写 Terraform 配置，这对于机器生成的基础设施模板非常有用。

### **102. 什么是 Pulumi 自动化 API？**
**答案：** 将 Pulumi 基础设施配置直接嵌入到应用程序代码中的 SDK（例如，在 Go 中以编程方式配置租户数据库的 SaaS 应用程序）。

### **103. 什么是Crossplane环境配置？**
**答案：** 将共享全局配置变量（AWS 账户 ID、环境名称）动态注入到 Crossplane Compositions 中。

### **104. 什么是 Ansible 事实收集（`setup` 模块）？**
**答案：** 在 playbook 执行时自动发现目标主机的硬件、操作系统、网络和磁盘信息并将其存储在 `ansible_facts` 中。

### **105. 什么是 Terraform `terraform_version` 约束？**
**答案：** 将配置锁定到兼容的引擎版本 (`required_version = ">= 1.5.0, < 2.0.0"`) 以防止语法不兼容问题。

### **106. 什么是 Terraform provider源地址？**
**答案：** 提供者的完全限定全局命名空间：`registry.terraform.io/hashicorp/aws`。

### **107. 什么是 OpenTofu 注册中心？**
**答案：** 一个开源的、社区运营的公共注册中心 (`get.opentofu.org`)，托管经过验证的 OpenTofu provider和模块。

### **108. 什么是 Terragrunt Run-All？**
**答案：** 按 DAG 依赖顺序 (`terragrunt run-all plan`) 在所有子目录中递归执行 Terraform 命令。

### **109. DynamoDB 中的 Terraform 远程状态锁定机制是什么？**
**答案：** 使用状态文件的 MD5 哈希和写入具有强一致性的 DynamoDB 表的唯一锁 ID 来防止并发应用。

### **110. 什么是 Infracost FinOps 左移？**
**答案：** 在 GitHub Pull Requests 上发布自动云成本增量评论，让开发人员在合并基础设施更改之前了解财务情况。

### **111. 什么是 Trivy IaC 扫描？**
**答案：** 扫描 Terraform、CloudFormation 和 Dockerfile 代码以进行 1,000 多个内置安全配置错误检查。

### **112. 什么是 Checkov Custom Rego 策略？**
**答案：** 在 Rego 中编写自定义组织合规性规则，Checkov 会根据 CI 中的 Terraform AST 结构进行评估。

### **113. 什么是 Ansible Galaxy？**
**答案：** 用于发现、下载和共享 Ansible 角色和集合的公共社区存储库。

### **114. 什么是 Pulumi Secrets Provider？**
**答案：** 使用云 KMS（AWS KMS、Azure Key Vault、HashiCorp Vault）加密静态状态下的敏感配置值。

### **115. 什么是 Crossplane 包管理器？**
**答案：** 将provider和配置作为在标准容器注册中心中打包和版本化的 OCI 工件进行分发和安装。

### **116. 什么是 Terraform 状态检查 (`terraform state show`)？**
**答案：** 打印 Terraform 管理的单个特定资源的确切属性和当前活动状态。

### **117. 什么是 Terraform 状态列表 (`terraform state list`)？**
**答案：** 列出状态文件中当前跟踪的所有资源地址。

### **118. 什么是 Terraform 计划输出文件 (`-out=tfplan`)？**
**答案：** 将计算的计划二进制文件保存到磁盘，保证 `terraform apply tfplan` 执行精确评估的差异，而无需重新查询云 API。

### **119. 什么是 Terraform 变量验证（`validation` 块）？**
**答案：** 在执行之前对输入变量强制执行自定义正则表达式和逻辑规则：
```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

### **120. 什么是输出中的 Terraform 敏感变量？**
**答案：** 从敏感变量派生的输出值会自动标记为敏感，并在 CLI 输出中被抑制。

### **121. 什么是 Terraform 动态提供者凭证？**
**答案：** 在 `terraform apply` 期间动态地将来自 CI 系统（GitHub Actions）的 OIDC 令牌交换为临时云提供商凭证。

### **122. 什么是 Terraform 状态拉动 (`terraform state pull`)？**
**答案：** 从远程后端下载原始 JSON 状态文件并将其输出到标准输出。

### **123. 什么是 Terraform 状态推送 (`terraform state push`)？**
**答案：** 手动上传修改后的状态文件到远程后端（用于状态灾难恢复）。

### **124. 什么是 Terraform Enterprise 私有模块注册中心？**
**答案：** 具有内置版本控制、文档生成和访问控制的内部组织模块注册中心。

### **125. 什么是 Terragrunt 脚手架？**
**答案：** 一个 CLI 命令，可从源 Terraform 模块自动生成样板 Terragrunt 配置文件。

### **126. 什么是 OpenTofu 状态迁移？**
**答案：** OpenTofu 原生读取和写入现有的 Terraform 状态文件，并具有 100% 向后兼容性。

### **127. 什么是 Ansible Jinja2 模板？**
**答案：** 使用 Jinja2 语法通过变量替换和循环动态生成配置文件（`template` 模块）。

### **128. 什么是 Ansible 的 block 与 rescue 块？**
**答案：** playbook中的异常处理：执行`block`中的任务；如果有任何失败，则执行 `rescue` 中的任务进行修复。

### **129. 什么是 Ansible 检查模式 (`--check`)？**
**答案：** 试运行执行，报告将进行哪些更改，而无需实际修改托管目标服务器。

### **130. 什么是 Pulumi 策略即代码 (CrossGuard)？**
**答案：** 在配置资源之前，在用 TypeScript 或 Python 编写的 Pulumi 堆栈中强制执行组织合规性规则。

### **131. 什么是 Crossplane Provider AWS 与 Upjet AWS？**
**答案：** Upjet 根据 Terraform provider模式自动生成 Crossplane provider，确保 100% 的云资源覆盖。

### **132. 什么是 Terraform 云代理？**
**答案：** 部署在私有 VPC 中的自托管工作进程，用于针对内部私有资源执行 Terraform Cloud 运行。

### **133. 什么是 Terraform 变量定义文件 (`terraform.tfvars`)？**
**答案：** 由 Terraform 自动加载的文件，其中包含声明的输入变量的键值分配。

### **134. 什么是 Terraform 工作空间隔离反模式？**
**答案：** 在环境需要不同 AWS 账户、IAM 角色或后端配置时，仍使用工作区来隔离预发布环境和生产环境。

### **135. 什么是 Terraform 状态文件锁定超时 (`-lock-timeout`)？**
**答案：** 指示 Terraform 在失败之前等待 $N$ 持续时间（例如 `-lock-timeout=5m`）来获取状态锁。

### **136. 什么是 Terraform 输出值插值？**
**答案：** 使用 `module.<name>.<output_name>` 在父模块中引用子模块输出。

### **137. 什么是 Terraform 隐式依赖？**
**答案：** 当一个资源引用另一资源 (`vpc_id = aws_vpc.main.id`) 的属性时，自动建立依赖关系。

### **138. 什么是 Terraform 显式依赖项 (`depends_on`)？**
**答案：** 当 HCL 代码中不存在直接属性引用时，手动声明依赖顺序。

### **139. 子模块中的 Terraform provider别名是什么？**
**答案：** 通过 `providers` 映射块将自定义provider配置传递到子模块中。

### **140. 什么是 OpenTofu 后端提前求值？**
**答案：** OpenTofu 原生支持在后端配置块内对变量和函数求值。

### **141. 什么是 Ansible Delegate_To？**
**答案：** 在针对某台主机运行 playbook 时，将特定任务交给另一台主机执行（例如，在控制节点上将实例从负载均衡器中移除）。

### **142. 什么是 Ansible Local_Action？**
**答案：** 将任务委派到 Ansible 控制机本地执行的简写语法。

### **143. 什么是 Pulumi 资源转换？**
**答案：** 拦截 Pulumi stack 中所有资源的参数，并以编程方式进行修改（例如，自动为所有资源添加标签）。

### **144. 什么是 Crossplane 连接机密？**
**答案：** 将云提供商生成的数据库密码和终端节点 URL 直接写入 Kubernetes Secret 对象，供应用程序使用。

### **145. Terraform S3 后端键的命名约定是什么？**
**答案：** 使用结构化的 S3 路径存储状态文件：`env://prod/network/terraform.tfstate`。

### **146. 什么是 Terraform 后端重新初始化（`terraform init -reconfigure`）？**
**答案：** 从头重新配置远程后端设置，忽略 `.terraform/` 中缓存的现有后端配置。

### **147. 什么是 Terraform 后端迁移（`terraform init -migrate-state`）？**
**答案：** 自动将状态数据从一种后端迁移到另一种后端（例如，从本地状态迁移到远程 S3）。

### **148. 什么是 Terraform Provider Framework 中的自定义函数？**
**答案：** 现代 provider 插件提供的用户自定义 HCL 函数，用于执行专门的字符串或加密转换。

### **149. 什么是 Terragrunt 钩子？**
**答案：** 在 Terraform 执行前后运行自定义脚本或 CLI 命令（`before_hook`、`after_hook`）。

### **150. 什么是 OpenTofu 注册中心镜像？**
**答案：** 在隔离网络环境中，将 provider 和模块下载重定向到企业私有镜像站。

### **151. 什么是 Ansible 元依赖（`meta/main.yml`）？**
**答案：** 声明在父角色运行前必须自动执行的前置角色。

### **152. 什么是 Ansible 自定义过滤器插件？**
**答案：** 编写自定义 Python 函数，扩展 playbook 中的 Jinja2 模板转换能力。

### **153. 什么是 Pulumi ComponentResource？**
**答案：** 一种更高层的逻辑资源，将多个基础云资源聚合为单个可复用组件。

### **154. 什么是 Crossplane Provider Config？**
**答案：** 一个 Kubernetes CRD，用于定义 Crossplane 中特定云提供商的身份验证凭证和角色代入配置。

### **155. 什么是 Terraform Flatten 函数（`flatten()`）？**
**答案：** 将嵌套列表展平为单个列表，常用于嵌套动态块集合。

### **156. 什么是 Terraform Element 函数（`element()`）？**
**答案：** 根据给定索引从列表中获取元素，并采用取模回绕行为处理索引。

### **157. 什么是 Terraform SetProduct 函数（`setproduct()`）？**
**答案：** 计算多个集合或列表的笛卡尔积，以生成环境和子网的组合。

### **158. 什么是 Terraform Zipmap 函数（`zipmap()`）？**
**答案：** 使用键列表及其对应的值列表构造一个映射。

### **159. 什么是 Terraform One 函数（`one()`）？**
**答案：** 将包含零个或一个元素的列表转换为标量值或 `null`；如果列表包含多个元素，则报错。

### **160. 什么是 OpenTofu 状态加密密钥派生？**
**答案：** 使用 PBKDF2 和 SHA256 从口令派生加密密钥，用于本地和远程状态加密。

### **161. 什么是 Terragrunt 自动初始化？**
**答案：** 当后端设置或 provider 配置发生变化时，Terragrunt 自动执行 `terraform init`。

### **162. 什么是 Ansible 查询（`lookup()`）？**
**答案：** 在 playbook 执行期间动态查询外部数据源（环境变量、HashiCorp Vault、AWS SSM）。

### **163. 什么是 Ansible Lineinfile 模块？**
**答案：** 使用正则表达式匹配，确保文件中存在特定文本行，或修改该行。

### **164. 什么是 Pulumi stack 输出引用？**
**答案：** 读取另一个 Pulumi stack 导出的输出值（`new StackReference("org/proj/prod")`）。

### **165. 什么是 Crossplane 管理策略？**
**答案：** 精细控制 Crossplane 可以对云资源执行哪些 CRUD 操作（`ObserveOnly`、`Create`、`Update`、`Delete`）。

### **166. Terraform 模块的 Git 源语法是什么？**
**答案：** 使用标签引用 Git 中的模块：`source = "git::https://github.com/org/repo.git?ref=v1.2.0"`。

### **167. 什么是 Terraform Git 子目录源？**
**答案：** 引用 Git 仓库子目录中的模块：`source = "git::https://github.com/org/repo.git//modules/vpc?ref=v1.2.0"`。

### **168. 什么是 Terraform provider 缓存失效？**
**答案：** 删除 `.terraform/providers` 目录，强制重新下载 provider 插件。

### **169. 什么是 Terraform Cloud 工作区的 VCS 集成？**
**答案：** 向 GitHub/GitLab 的特定分支提交 Git commit 时，自动触发 `terraform plan` 和 `terraform apply`。

### **170. 什么是 OpenTofu 测试框架（`tofu test`）？**
**答案：** 一个原生测试框架，可基于临时基础设施评估 HCL 断言块，无需第三方测试引擎。

### **171. 什么是 Terragrunt Include 块？**
**答案：** 将父级 `terragrunt.hcl` 文件的配置继承到子环境目录中。

### **172. 什么是 Ansible Become（`become: true`）？**
**答案：** 一种提权机制，以 `sudo` 或 root 权限在目标节点上执行任务。

### **173. 什么是 Ansible 标签（`--tags`）？**
**答案：** 执行 playbook 中带有特定标签的部分任务。

### **174. 什么是 Pulumi 云提供商的动态 provider？**
**答案：** 使用 TypeScript/Python 编写自定义 provider，为专用 REST API 实现 CRUD 方法。

### **175. 什么是 Crossplane Composition 补丁？**
**答案：** 将抽象 Claim 清单中的字段（例如，存储大小）映射到底层具体云资源中（例如，EBS 卷规格）。

### **176. 什么是 Terraform 仅刷新状态（`terraform apply -refresh-only`）？**
**答案：** 更新状态文件以反映真实云资源属性，而不修改任何实际云资源。

### **177. 什么是 Terraform Target 参数（`-target`），为什么它是一种反模式？**
**答案：** 将 plan/apply 限制为单个资源。*风险：绕过依赖图跟踪，导致孤立资源和配置漂移。*

### **178. 什么是 Terraform 并行度参数（`-parallelism=N`）？**
**答案：** 控制 Terraform 同时并行执行的资源操作数量（默认值：10）。

### **179. 什么是 OpenTofu provider 签名验证失败？**
**答案：** 当下载的 provider 插件校验和与 `.terraform.lock.hcl` 不匹配时发生，表明文件损坏或被篡改。

### **180. 什么是 Terragrunt Generate 块？**
**答案：** 在执行前，动态地在工作目录中自动生成 `.tf` 样板文件（provider 配置、后端配置）。

### **181. 什么是 Ansible Stat 模块？**
**答案：** 获取远程主机上文件的文件系统状态和元数据（是否存在、权限、校验和）。

### **182. Ansible 的 Template 与 Copy 模块有什么区别？**
**答案：** `copy` 按字节原样复制静态文件；`template` 先通过 Jinja2 渲染动态变量和循环，再进行复制。

### **183. 什么是 Pulumi 动态机密？**
**答案：** 将 Pulumi 与 HashiCorp Vault 集成，在云资源供应期间动态签发短期凭证。

### **184. 什么是 Crossplane 调谐速率限制？**
**答案：** 配置控制器的调谐间隔，防止触发云提供商的 API 速率限制。

### **185. 什么是 Terraform 状态锁 ID？**
**答案：** 在操作开始时生成的唯一 UUID，记录在锁存储中，用于标识持锁进程。

### **186. 什么是 Terraform Plan 精简警告（`-compact-warnings`）？**
**答案：** 精简 CLI 终端中的警告输出，使日志更清晰。

### **187. 什么是 Terraform 调试日志（`TF_LOG=DEBUG`）？**
**答案：** 启用详细的内部调试日志，输出原始的云 API HTTP 请求和响应负载。

### **188. 什么是从 Terraform 1.6+ 迁移到 OpenTofu 的迁移指南？**
**答案：** OpenTofu 为 Terraform 配置和状态文件提供可直接替换的 CLI。

### **189. 什么是 Terragrunt 试运行？**
**答案：** 验证配置继承，而不执行底层 Terraform 二进制程序。

### **190. 什么是 Ansible Vault 重新设密（`ansible-vault rekey`）？**
**答案：** 修改现有 Ansible Vault 加密文件的加密密码。

### **191. 什么是 Ansible Facts 缓存？**
**答案：** 使用 Redis 或 JSON 文件，在多次 playbook 运行之间持久保存采集到的主机事实信息，以加快执行速度。

### **192. 什么是 Pulumi 原生 provider？**
**答案：** 直接从云提供商 OpenAPI 规范自动生成的 provider（例如 `pulumi-aws-native`），可在新云 API 发布当天提供支持。

### **193. 什么是 Crossplane Provider-Kubernetes？**
**答案：** 使用 Crossplane CRD 管理目标集群中的任意 Kubernetes 资源。

### **194. 什么是 Terraform 工作区删除（`terraform workspace delete`）？**
**答案：** 删除空工作区；如果工作区状态中仍跟踪着资源，则操作失败。

### **195. 什么是 Terraform 输出 JSON 格式（`terraform output -json`）？**
**答案：** 以机器可读的 JSON 格式输出所有模块输出值，供脚本使用。

### **196. 什么是 OpenTofu 注册中心身份验证？**
**答案：** 在 CLI 配置中设置访问令牌，以向私有 OpenTofu 模块注册中心进行身份验证。

### **197. 什么是 Terragrunt 本地输入？**
**答案：** 从 `terragrunt.hcl` 直接向 Terraform 模块传递特定环境的变量。

### **198. 什么是 Ansible Galaxy 依赖清单（`requirements.yml`）？**
**答案：** 声明在 playbook 执行前需要自动下载的第三方角色和集合。

### **199. 什么是 Pulumi 策略即代码的执行级别（`mandatory` 与 `advisory`）？**
**答案：** `advisory` 输出警告；`mandatory` 会在违反合规规则时阻止 stack 更新。

### **200. 什么是 Crossplane 健康状态（`Ready: True`）？**
**答案：** 一个 Kubernetes 状况，表示底层实际云资源已经成功创建、完成初始化并可正常工作。
