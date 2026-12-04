# **容器和 Kubernetes - DevOps 面试问题（250 个问题）**

欢迎来到**容器和 Kubernetes** 专题合集，其中包含 **250 个全面的面试问题和详细答案**，涵盖 Docker、containerd、CRI-O、Kubernetes 核心和控制平面架构、高级网络（网关 API、Cilium/eBPF）、自动扩展（Karpenter、KEDA）、Helm、Pod 安全标准和深入的生产故障排除。

---

## 🟢 **第 1 部分：Docker、OCI 和容器运行时（问题 1-60）**

### **1. 什么是容器以及它与虚拟机有何根本区别？**
**答案：** 容器是在共享主机操作系统内核上运行的独立 Linux 进程，利用 Linux 命名空间（用于隔离）和 cgroup（用于资源限制）。虚拟机在虚拟机管理程序层（类型 1 或类型 2）之上运行完整的来宾操作系统，需要专用的虚拟硬件、千兆字节的 RAM 和几分钟的启动时间。容器共享主机内核，以毫秒为单位启动，消耗最少的系统资源。

### **2. 解释提供容器隔离的 7 个 Linux 命名空间。**
**答案：**
1. **PID（进程ID）：** 隔离进程树（容器将其主进程视为PID 1）。
2. **NET（网络）：** 隔离网络设备、IP 路由表、端口号和防火墙规则。
3. **MNT（挂载）：** 隔离文件系统挂载点（容器看到自己的根文件系统）。
4. **IPC（进程间通信）：** 隔离 POSIX 消息队列和共享内存段。
5. **UTS（UNIX 分时系统）：** 隔离主机名和域名。
6. **USER（用户 ID）：** 将容器内的 UID/GID 映射到主机上的不同 UID（例如，容器根 UID 0 映射到非特权主机 UID 10001）。
7. **CGROUP（控制组）：** 隔离 cgroup 根层次结构可见性。

### **3. 什么是 Linux cgroups（控制组）以及 cgroups v1 和 cgroups v2 之间的区别是什么？**
**答案：** cgroups 强制进程组的资源分配和限制（CPU、内存、磁盘 I/O、PID）。
- **cgroups v1：** 每个控制器（CPU、内存、blkio）都有独立的、不协调的资源层次结构。内存控制器无法跟踪缓冲写回 I/O。
- **cgroups v2（现代标准）：** 统一的单层次架构、统一的页面缓存和内存压力跟踪、强大的内存不足 (OOM) 处理和无 root 权限容器资源委派。

### **4. 解释容器运行时层次结构（高级运行时与低级运行时）。**
**答案：**
- **高级运行时（CRI 运行时）：** 管理容器生命周期、从镜像仓库中提取镜像、解压文件系统以及配置网络（例如，**containerd**、**CRI-O**）。
- **低级运行时（OCI 运行时）：** 直接与 Linux 内核交互以创建命名空间、设置 cgroup 并生成容器进程（例如 **runc**、**crun**、**youki**）。

### **5. 什么是开放容器计划 (OCI)？**
**答案：** Linux基金会下的一个开放治理项目，建立标准化规范：
1. **镜像规范：** 定义容器镜像的存档格式、清单 JSON 和层序列化。
2. **运行时规范：** 定义运行容器的配置（`config.json`）和生命周期操作（`create`、`start`、`kill`、`delete`）。
3. **分发规范：** 定义用于从 OCI 镜像仓库推送和拉取镜像的标准 HTTP API。

### **6. 什么是 `runc`？**
**答案：** OCI运行时规范的参考实现。它是一个用 Go 编写的轻量级 CLI 包装器，可配置 Linux 内核命名空间和 cgroup 来执行容器进程，然后退出。

### **7. 什么是 `containerd`，什么是 `containerd-shim`？**
**答案：** `containerd` 是业界标准的核心容器运行时，负责镜像传输、存储和执行。`containerd-shim` 是位于 containerd 与 `runc` 之间的轻量级守护进程。它持续运行，保持标准 I/O（stdin/stdout/stderr）流打开并保存退出码，无需主 containerd 守护进程始终连接，从而允许守护进程重启而不造成容器停机。

### **8. 什么是 CRI-O？**
**答案：** 专为 Kubernetes 开发的轻量级、专用 Kubernetes 容器运行时接口 (CRI) 运行时，直接运行符合 OCI 的容器，无需任何 Docker 或第三方开销。

### **9. 什么是沙盒容器运行时（例如 gVisor、Kata 容器）？**
**答案：**
- **gVisor (`runsc`)：** 用Go编写的应用程序内核，运行在用户空间，拦截并实现Linux系统调用，以在容器和主机内核之间提供强大的安全边界。
- **Kata Containers：** 在各自轻量、硬件隔离的微型虚拟机中运行每个容器（使用 QEMU 或 Cloud Hypervisor），每个虚拟机都有自己的客户机内核。

### **10. 什么是覆盖文件系统 (Overlay2)？**
**答案：** 联合挂载文件系统，将多个目录层组合成一个统一视图：
- **LowerDir（只读）：** 不可变的镜像层。
- **UpperDir（读写）：** 进行修改的临时容器层。
- **WorkDir：** 用于原子向上复制（copy-up）操作的内部临时工作空间。
- **MergedDir：** 呈现给容器的统一文件系统。

### **11. Docker 中的写时复制 (CoW) 是什么？**
**答案：** 底层只读镜像层中的文件在所有容器之间共享的策略。当容器尝试修改文件时，存储驱动程序会在修改文件之前将文件从下层复制到上层读写层，从而节省存储和内存。

### **12. 什么是多阶段 Dockerfile？为什么生产环境必须使用它？**
**答案：** 包含多个 `FROM` 指令的 Dockerfile。第一阶段包含繁重的编译器、SDK 和构建工具；后续阶段*仅*将已编译的二进制文件复制到最小的运行时基础镜像（例如 Distroless 或 Alpine）中，将镜像大小从 1GB 减小到 $< 30\text{MB}$ 并消除构建时安全漏洞。

### **13. 什么是 Distroless 镜像 (Google)？**
**答案：** 容器基础镜像*仅*包含应用程序二进制文件及其直接运行时依赖项。它们包含**零包管理器、零 shell（`/bin/sh`、`/bin/bash`）和零操作系统实用程序**，大大减少了攻击面和 CVE 数量。

### **14. Dockerfile 中的 `CMD` 和 `ENTRYPOINT` 有什么区别？**
**答案：**
- **`ENTRYPOINT`：** 定义容器启动时始终运行的核心可执行二进制文件。
- **`CMD`：** 提供传递给 `ENTRYPOINT` 的默认参数。 `CMD` 可以通过 CLI 参数 (`docker run image arg1`) 轻松覆盖，而 `ENTRYPOINT` 需要 `--entrypoint`。

### **15. 解释 `CMD ["node", "server.js"]`（Exec 形式）与 `CMD node server.js`（Shell 形式）。**
**答案：**
- **执行形式（JSON 数组）：** 直接生成二进制文件作为 **PID 1**。正确接收 Unix 信号（`SIGTERM`、`SIGINT`）以正常关闭。
- **Shell 形式：** 将命令包装在 `/bin/sh -c` 中。 shell 变为 PID 1，通常会吞掉 `SIGTERM`，从而防止应用程序排空连接并导致突然终止 (`SIGKILL`)。

### **16. 什么是 Rootless Docker / Rootless Podman？**
**答案：** 在没有主机 `root` 权限的非特权用户命名空间内运行容器守护程序和容器进程。如果发生容器突破漏洞，攻击者只能获得主机操作系统上的非特权用户权限。

### **17. 什么是 Docker 权能（`CAP_SYS_ADMIN`、`CAP_NET_ADMIN`）？**
**答案：** 将 Linux root 的整体权限拆分为细粒度的权能。默认情况下，Docker 会移除危险权能；DevOps 工程师应移除所有权能（`--cap-drop=ALL`），再显式添加严格必需的权能（`--cap-add=NET_BIND_SERVICE`）。

### **18. 为什么使用 `--privileged` 运行容器很危险？**
**答案：** `--privileged` 授予容器对所有主机设备的访问权限，禁用 AppArmor/SELinux 安全配置文件，并为容器提供完整的主机 root 功能，使容器逃逸变得微不足道。

### **19. 什么是容器中的僵尸进程（失效进程）？**
**答案：** 已完成执行但仍保留在进程表中的子进程，因为其父进程未读取其退出状态（`wait()` 系统调用）。如果容器内的 PID 1 没有回收孤儿子进程，则 PID 表耗尽，导致主机崩溃。

### **20. 什么是 `tini` / `dumb-init`？**
**答案：** 轻量级 init 系统设计为在容器内作为 PID 1 运行，以正确地将 Unix 信号 (`SIGTERM`) 转发到子进程并回收僵尸进程。

### **21. 什么是 Docker BuildKit？**
**答案：** Docker 中的现代容器构建引擎，支持并行多阶段构建、远程缓存导出/导入、不将机密写入镜像层的机密挂载（`RUN --mount=type=secret`），以及 SSH 转发。

### **22. 什么是多架构构建（`docker buildx`）？**
**答案：** 使用 QEMU 模拟和 binfmt_misc 将多个 CPU 架构（`linux/amd64`、`linux/arm64`、`linux/riscv64`）的容器镜像编译并打包到单个多架构清单列表中。

### **23. 什么是 OCI 镜像清单和清单列表？**
**答案：**
- **清单：** 一个 JSON 文档，指定组成镜像的配置哈希、媒体类型和层摘要。
- **清单列表（索引）：** 更高级别的 JSON 文档，将不同的 CPU 架构/操作系统组合映射到单个统一标签下的特定镜像清单。

### **24. 比较 Docker Bridge、主机和无网络模式。**
**答案：**
- **Bridge（默认）：** 在主机上创建私有虚拟以太网桥（`docker0`）；容器获取私有 IP 并通过 NAT/端口转发进行通信。
- **主机：** 容器直接共享主机网络命名空间，零网络隔离（无需端口映射，最大吞吐量）。
- **无：** 容器除了环回（`lo`）之外没有网络接口，完全气隙。

### **25. 什么是 Docker Swarm 与 Kubernetes？**
**答案：** Docker Swarm 是 Docker 的原生集群工具——设置简单，但在高级路由、自动扩展和生态系统集成方面受到限制。 Kubernetes 是行业标准的容器编排器，提供声明式协调、服务发现、自动扩展、复杂存储和广泛的扩展 API。

### **26. 什么是容器运行状况检查 (`HEALTHCHECK`)？**
**答案：** Dockerfile 中的指令定义了由容器引擎定期运行的命令（例如 `curl -f http://localhost:8080/healthz || exit 1`），以确定内部应用程序进程是否正常。

### **27. 什么是 Docker Volume、Bind Mount 和 tmpfs？**
**答案：**
- **卷：** 由主机存储 (`/var/lib/docker/volumes/`) 上的 Docker 管理，与主机文件系统隔离。
- **绑定挂载：** 将主机操作系统中的任意文件或目录挂载到容器中。
- **tmpfs Mount：** 将临时存储直接安装在主机内存 (RAM) 中，从不写入磁盘。

### **28. 什么是 Docker Compose？**
**答案：** 使用声明式 YAML 配置文件 (`docker-compose.yml`) 定义和运行多容器 Docker 应用程序的工具。

### **29. 什么是卡尼科？**
**答案：** 由 Google 开发的开源工具，可从 Kubernetes pod 或容器内的 Dockerfile 构建容器镜像，而无需 Docker 守护程序或特权 root 访问权限。

### **30. 什么是 Buildah、Podman 和 Skopeo？**
**答案：**
- **Buildah：** 专门构建无需守护程序的 OCI 容器镜像。
- **Podman：** 用于运行和管理 OCI 容器、pod 和镜像的无守护程序容器引擎。
- **Skopeo：** 一个 CLI 实用程序，用于直接在远程镜像仓库之间检查、复制和签署容器镜像，而无需在本地下载它们。

### **31. 如何将机密传递给 Docker 构建而不将其暴露在镜像历史记录中？**
**答案：** 使用 BuildKit 机密挂载：`RUN --mount=type=secret,id=mysecret cat /run/secrets/mysecret`。机密在构建期间挂载到内存中，绝不会存储在任何镜像层中。

### **32. Docker 中的镜像层缓存是什么？**
**答案：** Docker 会缓存每个 Dockerfile 指令的结果。如果一条指令及其前面的步骤不变，Docker 会重用缓存层。经常更改的指令（例如 `COPY . .`）必须放置在 Dockerfile 的底部。

### **33. `.dockerignore` 是什么？为什么它很重要？**
**答案：** 一个文件，它排除文件和目录（`node_modules`、`.git`、`.env`、构建日志）作为构建上下文的一部分发送到 Docker 守护进程，从而大大加快构建速度并防止机密泄漏。

### **34. 什么是容器存储接口 (CSI)？**
**答案：** 行业标准接口规范，允许第三方存储提供商（AWS EBS、Ceph、NetApp）在 Kubernetes 中为块和文件存储系统编写插件，而无需修改核心 Kubernetes 代码。

### **35. 什么是容器网络接口 (CNI)？**
**答案：** CNCF 规范和库提供标准化接口，用于在 Linux 容器和 Kubernetes Pod（例如 Calico、Cilium、AWS VPC CNI）中配置网络接口、IP 地址和路由。

### **36. 什么是容器运行时接口 (CRI)？**
**答案：** Kubernetes API 接口允许 `kubelet` 通过 gRPC 与异构容器运行时（containerd、CRI-O）进行通信，而无需重新编译 Kubernetes 二进制文件。

### **37. 什么是 Distroless 与 Alpine Linux 基础镜像？**
**答案：** Alpine 使用 `musl libc` 和 `apk` 包管理器（可能会导致 Python/Node 出现微妙的 C 扩展错误）。 Distroless 直接使用来自 Debian 的 `glibc` 和零 shell 或包管理器，提供更好的兼容性和最小的攻击面。

### **38. 什么是 Podman 四元组？**
**答案：** Podman 中的 systemd 生成器，可将声明式容器配置文件转换为本机 `systemd` 服务单元，将容器作为标准 Linux 系统服务进行管理。

### **39. 什么是 Docker 上下文？**
**答案：** 一种允许在不同端点（例如本地守护进程、远程 SSH 服务器、AWS ECS）之间切换目标 Docker CLI 引擎的机制。

### **40. 什么是 Docker 内容信任 (DCT)？**
**答案：** 利用数字签名来验证发布者以及使用 Notary 从镜像仓库中提取的容器镜像的完整性的系统。

### **41. 什么是 OCI 工件？**
**答案：** 使用 OCI 规范打包并存储在标准 OCI 容器镜像仓库中的任何非容器文件类型（Helm Chart、WebAssembly 模块、OPA 策略、SBOM）。

### **42. 什么是 Docker Scout / Trivy？**
**答案：** 容器安全和漏洞分析工具，可分析镜像层，检测操作系统包中的 CVE 和语言依赖关系，并提供修复建议。

### **43. OCI 中的 `cgroups.json` / `config.json` 是什么？**
**答案：** 由 `runc` 读取的声明式规范，用于定义命名空间、挂载、权能、进程参数和资源限制，从而启动容器。

### **44. 什么是 Flatpak、Snap、Docker 容器？**
**答案：** Flatpak 和 Snap 是桌面应用程序沙箱分发格式； Docker 容器针对无头服务器进程和具有标准化 OCI 规范的微服务进行了优化。

### **45. 什么是容器中的fork 炸弹以及如何预防它？**
**答案：** 恶意进程反复生成无限子进程以耗尽内核 PID 表。使用 cgroups PID 限制（`--pids-limit 100` 或 Kubernetes `podPidsLimit`）来防止。

### **46. 什么是容器中的内存交换？**
**答案：** 一个 Linux 内核参数（`--memory-swappiness`），控制内存在压力下将容器匿名内存页换出到磁盘的积极程度。

### **47. 什么是 OOMKilled（退出代码 137）？**
**答案：** 当容器进程的物理内存使用量超过分配的 cgroup 内存限制 (`limits.memory`) 时，Linux 内核内存不足终止机制会终止容器进程。

### **48. 什么是 CPU CFS（完全公平调度程序）限制？**
**答案：** 内核在一段时间内（通常是 100 毫秒）强制执行容器 CPU 限制。如果容器在前 20 毫秒内耗尽其分配的配额，则在剩余的 80 毫秒内它将受到限制（冻结），从而导致严重的延迟峰值。

### **49. 什么是`seccomp`（安全计算模式）？**
**答案：** Linux 内核安全工具可过滤容器进程允许对内核进行的系统调用，从而阻止危险的系统调用（例如，`reboot`、`ptrace`）。

### **50. 什么是容器的 AppArmor / SELinux？**
**答案：** 强制访问控制 (MAC) 内核安全模块，无论用户权限如何，都可以在容器上强制实施细粒度文件系统和进程权限配置文件。

### **51. 什么是 `docker system prune`？**
**答案：** 一个 CLI 命令，用于清理未使用的 Docker 数据：已停止的容器、悬挂的镜像、未使用的构建缓存和网络。

### **52. 什么是 Docker 插件？**
**答案：** 进程外扩展，为 Docker 守护进程添加功能（自定义网络驱动程序、卷驱动程序、日志记录驱动程序）。

### **53. Docker 中的 `iptables` 是什么？**
**答案：** Linux 防火墙实用程序 Docker 配置为在物理接口和虚拟桥接接口 (`docker0`) 之间路由数据包，执行网络地址转换 (NAT)。

### **54. 什么是 Docker 守护进程 (`dockerd`)？**
**答案：** 管理 Docker 对象（镜像、容器、网络、卷）并监听 Docker REST API 请求的持久后台进程。

### **55. 什么是容器镜像摘要？**
**答案：** 镜像清单的不可变、内容寻址 SHA256 加密哈希（例如 `image@sha256:abcd...`），保证即使可变标签发生变化，镜像内容仍完全一致。

### **56. 什么是 Dockerfile 中的层失效？**
**答案：** 当 Dockerfile 中的指令发生更改时，Docker 会使该指令的缓存失效，并强制所有后续指令从头开始执行。

### **57. 什么是 Docker 套接字 (`/var/run/docker.sock`)？**
**答案：** Docker CLI 用于与 Docker 守护进程通信的 UNIX 域套接字。将此套接字挂载到容器中将授予该容器对主机 Docker 守护进程的完全根控制权。

### **58. 什么是容器证明？**
**答案：** 附加到容器镜像的加密签名声明，用于验证其构建来源、测试结果和漏洞扫描合规性。

### **59. 什么是 `cri-dockerd`？**
**答案：** 适配器 shim，允许 Kubernetes 在 Kubernetes 删除内置 `dockershim` 后继续使用旧版 Docker Engine 作为 CRI 运行时。

### **60. 什么是 Firecracker MicroVM？**
**答案：** AWS 开发的开源虚拟化技术，可在 5 毫秒内以最小的内存占用创建轻量级、安全的微虚拟机，为 AWS Lambda 和 Fargate 提供支持。

---

## 🟡 **第 2 部分：Kubernetes 核心架构和控制平面（问题 61–140）**

### **61. Kubernetes 主/控制平面的核心组件是什么？**
**答案：**
1. **`kube-apiserver`：** 集中式 REST API 网关和验证中心；唯一与 `etcd` 通信的组件。
2. **`etcd`：** 分布式、高度一致的键值存储保存整个集群状态。
3. **`kube-scheduler`：** 根据资源请求、关联性、污点和拓扑将未调度的 Pod 分配给最佳工作节点。
4. **`kube-controller-manager`：** 运行核心协调控制循环（节点生命周期、部署、ReplicaSet、ServiceAccount 控制器）。
5. **`cloud-controller-manager`：** 与负载均衡器、路由表和块卷的底层云提供商 API 集成。

### **62. Kubernetes Worker Node 的核心组件是什么？**
**答案：**
1. **`kubelet`：** 与 API 服务器通信的节点代理，监视分配给节点的 PodSpec，并命令 CRI 运行时启动容器。
2. **`kube-proxy`：** 管理每个节点上的网络路由和 iptables/IPVS 数据包过滤规则，以实现 Kubernetes `Service` 抽象。
3. **容器运行时 (CRI)：** 执行容器进程的运行时 (containerd/CRI-O)。

### **63. 解释 `etcd` 的内部结构以及它如何保持数据一致性。**
**答案：** `etcd` 是一个仅附加的分布式键值存储，实现 **Raft 共识算法**。它需要奇数个节点（3 或 5）才能形成法定人数 ($\lfloor N/2 \rfloor + 1$)。它在提交到内存之前将更新写入预写日志 (WAL)，从而提供可线性化的读取和严格的可串行性。

### **64. 什么是 Kubernetes Pod？**
**答案：** Kubernetes 中最小的可部署计算单元。 Pod 封装一个或多个共置容器，这些容器共享完全相同的网络命名空间（IP 地址和端口空间）、IPC 命名空间和共享存储卷。

### **65. 什么是暂停容器（`infra` 容器）？**
**答案：** 每个 Pod 中都会首先生成一个运行无限睡眠循环的最小容器。它建立并保存共享的网络、IPC 和 UTS 命名空间。应用程序容器加入暂停容器的命名空间 (`--net=container:pause`)，允许 Pod 中的容器通过 `localhost` 进行通信。

### **66. 什么是 Kubernetes 部署、ReplicaSet 和 Pod？**
**答案：**
- **Pod：** 容器的运行实例。
- **ReplicaSet：** 确保指定数量的相同 Pod 副本在任何给定时间都在运行。
- **部署：** 管理 ReplicaSet 的声明式滚动更新、回滚和版本历史记录的更高级别控制器。

### **67. 什么是 StatefulSet 以及它与 Deployment 有何不同？**
**答案：** StatefulSet 管理有状态应用程序，需要：
1. 稳定、唯一的网络标识符（`pod-0`、`pod-1`）。
2. 有序、顺序部署和滚动更新。
3. 通过 `volumeClaimTemplates` 进行专用、持久的卷绑定，在 Pod 重新调度过程中持续存在。

### **68. 什么是 DaemonSet？**
**答案：** 确保所有（或选定的）工作节点恰好运行特定 Pod 的一份副本。用于节点级代理（Cilium CNI、Fluent Bit 日志传送器、Prometheus `node_exporter`）。

### **69. 什么是 Kubernetes 作业与 CronJob？**
**答案：**
- **作业：** 生成一个或多个 Pod，并确保其中指定数量的 Pod 成功终止（运行至完成的批处理任务）。
- **CronJob：** 基于标准 cron 表达式定期调度和执行 `Job` 对象。

### **70. 解释 Kubernetes 服务类型（ClusterIP、NodePort、LoadBalancer、ExternalName）。**
**答案：**
- **ClusterIP（默认）：** 在内部集群 IP 上公开服务，*仅*在集群内可访问。
- **NodePort：** 在每个工作节点的物理 IP 上的静态高端口 (`30000-32767`) 上公开服务。
- **LoadBalancer：** 配置外部云负载均衡器（例如 AWS NLB/ALB）并将流量路由到 NodePort/ClusterIP。
- **ExternalName：** 将服务映射到 CNAME DNS 记录（例如 `my-db.external.com`），无需代理。

### **71. 什么是无头服务 (`clusterIP: None`)？**
**答案：** 不分配 ClusterIP 的 Service。CoreDNS 直接返回所有后端 Pod IP 各自的 `A` 记录，允许客户端直接建立对等连接（用于 StatefulSet、Kafka 和 Cassandra）。

### **72. 什么是 Kubernetes Ingress 与 Ingress Controller？**
**答案：**
- **入口：** 定义第 7 层 HTTP/HTTPS 路由规则、TLS 终止和主机/路径路由的声明式 API 资源。
- **Ingress Controller：** 实际的反向代理守护进程（Nginx Ingress、Envoy、Traefik），用于监视 Ingress 资源并配置路由规则。

### **73. 什么是 Kubernetes 网关 API？**
**答案：** Ingress 的现代继承者提供面向角色的资源分离：
- `GatewayClass`（集群运营商定义基础设施）。
- `Gateway`（平台工程师配置监听器、端口、TLS）。
- `HTTPRoute` / `GRPCRoute`（开发人员定义路由路径和流量分割）。

### **74. 解释 Kubernetes 命名空间及其隔离边界。**
**答案：** 物理集群内的虚拟集群为对象名称、RBAC 策略和 ResourceQuotas 提供逻辑范围。默认情况下，命名空间**不**提供网络隔离（需要 NetworkPolicies）。

### **75. 什么是 ConfigMap 与 Secret？**
**答案：**
- **ConfigMap：** 将非机密配置数据存储在作为环境变量或卷文件挂载的键值对中。
- **机密：** 存储以 Base64 编码的敏感数据（密码、令牌、密钥）。当启用 KMS 加密时，静态加密存储在 `etcd` 中。

### **76. 什么是持久卷 (PV) 与持久卷声明 (PVC)？**
**答案：**
- **PV：** 由管理员或 StorageClass 在集群中配置的存储资源（例如 AWS EBS 卷）。
- **PVC：** 用户指定大小和访问模式的存储请求（`ReadWriteOnce`、`ReadOnlyMany`、`ReadWriteMany`）。

### **77. 什么是动态卷配置（StorageClass）？**
**答案：** 当开发人员创建引用 `StorageClass` 的 PVC 时，Kubernetes 自动按需配置底层云存储卷（例如，通过 CSI 创建 AWS gp3 卷）的机制。

### **78. 解释 Kubernetes 存储访问模式。**
**答案：**
- **RWO (ReadWriteOnce)：** 卷可以由单个工作节点以读写方式挂载。
- **ROX（ReadOnlyMany）：** 卷可以同时由多个工作节点以只读方式挂载。
- **RWX (ReadWriteMany)：** 卷可以由许多工作节点同时以读写方式挂载（例如，AWS EFS、NFS）。
- **RWOP (ReadWriteOncePod)：** 卷只能由单个 Pod 实例以读写方式挂载。

### **79. 什么是 Kubernetes ServiceAccount (SA)？**
**答案：** 分配给 Pod、用于向 Kubernetes API Server 进行身份验证的身份。令牌自动挂载到 `/var/run/secrets/kubernetes.io/serviceaccount/token`。

### **80. 解释 Kubernetes RBAC：角色与 ClusterRole、RoleBinding 与 ClusterRoleBinding。**
**答案：**
- **Role：** 授予严格限定在单个命名空间内的 API 权限（操作动词：`get`、`list`、`create`）。
- **ClusterRole：** 授予跨所有命名空间和集群范围资源（节点、PV）的集群范围权限。
- **RoleBinding：** 将 Role 或 ClusterRole 分配给特定命名空间内的主题。
- **ClusterRoleBinding：** 在整个集群范围内将 ClusterRole 绑定到主体。

### **81. 什么是准入控制器？**
**答案：** 在身份验证和授权之后、对象持久化到 `etcd` *之前*拦截 API Server 请求的插件。
- **变更型准入控制器：** 修改对象（例如注入 Sidecar）。
- **验证型准入控制器：** 强制执行安全策略，接受或拒绝对象（例如 Kyverno、OPA）。

### **82. 解释 Liveness、Readiness 和 Startup Probe 之间的区别。**
**答案：**
- **启动探针：** 验证旧版缓慢启动应用程序是否已启动。禁用活动性和就绪性检查，直到通过。
- **Liveness Probe：** 检查应用程序进程是否正在运行且健康。如果失败，`kubelet` 会重新启动容器。
- **就绪探针：** 检查容器是否准备好接受传入的网络流量。如果失败，Pod 的 IP 将从服务端点中删除。

### **83. 什么是初始化容器？**
**答案：** 在主应用程序容器启动*之前*依次运行并执行完毕的专用容器。用于阻塞性任务（等待数据库可用、执行迁移）。

### **84. 什么是临时容器？**
**答案：** 注入到现有正在运行的 Pod 中的临时容器，用于交互式调试和网络故障排除 (`kubectl debug`)，无需重新启动 Pod。

### **85. 什么是 Pod 中断预算 (PDB)？**
**答案：** 限制应用程序 Pod 副本数量的策略，这些副本在自愿中断（节点排空、集群升级）期间可能同时不可用。

### **86. 什么是资源请求与限制？**
**答案：**
- **请求：** 为 Pod 分配的保证的最低 CPU 和内存。由 `kube-scheduler` 用于将 Pod 放置在节点上。
- **限制：** Pod 允许消耗的 CPU 和内存的硬上限。 CPU超出限制导致CFS限流；内存超出限制会触发 OOMKill。

### **87. 什么是 Kubernetes 服务质量 (QoS) 类别？**
**答案：**
1. **保证：** 每个容器都有相同的 CPU 和内存请求和限制。在资源耗尽期间最后被驱逐。
2. **突发：** 请求已设置且低于限制。当Guaranteed pod需要资源时被驱逐。
3. **BestEffort：** 设置零请求和限制。在节点内存压力期间首先被驱逐。

### **88. 什么是节点亲和性和反亲和性？**
**答案：**
- **节点亲和性：** 根据节点标签（`requiredDuringScheduling...` 或 `preferredDuringScheduling...`）约束 Pod 可以调度到哪些节点。
- **Pod反亲和性：** 防止同一服务的多个副本调度在同一节点或AZ上，以保证高可用性。

### **89. 什么是污点和容忍？**
**答案：**
- **污点：** 应用于 **节点** 以排斥 Pod（`key=value:NoSchedule`、`NoExecute`）。
- **容忍：** 应用于 **Pod**，允许它在匹配的带污点节点上进行调度（例如，在专用 GPU 节点上调度 GPU 工作负载）。

### **90. 什么是拓扑分布约束？**
**答案：** 基于标签选择器 (`maxSkew: 1`) 控制 Pod 如何在故障域（可用区、机架、节点）中均匀分布的规则。

### **91. 什么是 Kubelet 驱逐管理器？**
**答案：** kubelet 中的一个主动子系统，用于监控节点内存、磁盘和 PID 使用情况。当违反阈值 (`memory.available < 100Mi`) 时，它会驱逐优先级较低的 Pod 以防止节点故障。

### **92. 什么是 PriorityClass 和抢占？**
**答案：** 定义 Pod 的相对重要性 (`value: 1000000`)。如果高优先级 Pod 由于缺乏资源而无法调度，调度程序会抢占（驱逐）低优先级 Pod 以释放容量。

### **93. 什么是水平 Pod 自动缩放器 (HPA)？**
**答案：** 一个控制循环，根据观察到的 CPU/内存利用率或自定义外部指标自动调整 Deployment 中 Pod 副本的数量。

### **94. 什么是垂直 Pod 自动缩放器 (VPA)？**
**答案：** 根据历史运行时分析自动推荐或更新CPU和内存资源请求/限制的控制器。

### **95. 什么是 KEDA（Kubernetes 事件驱动的自动缩放）？**
**答案：** 一个自动缩放器，可根据外部事件源（Kafka 消费者延迟、AWS SQS 队列、RabbitMQ、Prometheus 指标）将 Kubernetes 工作负载从 0 扩展到数百。

### **96. Karpenter是什么？**
**答案：** 由 AWS 开发的开源高性能节点自动缩放器，可绕过本机 Auto Scaling 组，在几秒钟内直接通过 EC2 Fleet API 预置大小合适的 EC2 实例。

### **97. 什么是Karpenter节点整合？**
**答案：** 这是一项自动化功能，Karpenter 不断评估集群计算浪费，从未充分利用的节点中排出 Pod，并用更便宜、大小合适的单个实例替换它们。

### **98. 什么是集群自动缩放器 (CA)？**
**答案：** 传统的自动缩放器，当 Pod 进入 `Pending` 状态时，通过修改底层云自动缩放组 (ASG) 的所需容量来添加或删除工作节点。

### **99. Kubernetes 中的 CoreDNS 是什么？**
**答案：** 作为集群服务运行的内部 DNS 服务器，用于解析 Pod 的内部服务名称 (`my-svc.my-ns.svc.cluster.local`) 和外部域。

### **100. 什么是 NodeLocal DNSCache？**
**答案：** DaemonSet 在每个工作节点上运行本地 DNS 缓存代理，减少 CoreDNS 网络查询、UDP 数据包丢失和 glibc `ndots:5` 延迟风暴。

### **101. 什么是 Kubernetes Endpoints 与 EndpointSlice API？**
**答案：**
- **端点：** 跟踪支持服务的所有 pod IP 的整体对象；在 5,000 个 pod 服务中更新 1 个 pod 重写了整个对象，导致 etcd 超载。
- **EndpointSlice：** 将支持 Pod 端点分割为每个 100 个端点的可扩展块，从而极大地提高集群可扩展性。

### **102. 什么是 `kube-proxy` IPVS 模式与 iptables 模式？**
**答案：**
- **iptables：** 线性顺序评估规则（$O(N)$）。随着服务数量达到数千个，数据包处理延迟显著增大。
- **IPVS（IP 虚拟服务器）：** Linux 内核哈希表查找 ($O(1)$)。无论服务规模如何，都能提供一致的亚毫秒级吞吐量。

### **103. 什么是 Cilium eBPF CNI？**
**答案：** 下一代 CNI 插件，用直接加载到 Linux 内核套接字层的 eBPF 程序替换 `kube-proxy` 和 iptables，提供 $O(1)$ 路由、第 7 层可见性和透明加密。

### **104. 什么是 Kubernetes 网络策略？**
**答案：** 声明式防火墙资源，使用标签选择器控制第 3 层和第 4 层 Pod 之间的流量。

### **105. 什么是默认拒绝网络策略？**
**答案：** 选择具有空入口/出口规则的命名空间中的所有 Pod 的策略，阻止所有传入和传出网络流量，直到明确列入白名单。

### **106. 什么是 Pod 安全准入 (PSA)？**
**答案：** 旧版 PodSecurityPolicies (PSP) 的内置替代品，通过命名空间标签强制执行三个安全配置文件（**特权**、**基线**、**受限**）。

### **107. Kubernetes 中的 OPA Gatekeeper 是什么？**
**答案：** 准入控制器，跨 Kubernetes 清单强制执行用 Rego 编写的自定义组织治理策略。

### **108. 什么是 Kyverno？**
**答案：** 用纯 YAML 编写的 Kubernetes 原生策略引擎，用于验证、变异和生成资源并验证容器镜像签名。

### **109. 什么是 Helm，什么是 Helm Hook？**
**答案：** Kubernetes 的包管理器。 Helm Hooks（`pre-install`、`post-upgrade`、`pre-delete`）允许在Chart 发布期间在定义的生命周期点执行特定作业（数据库迁移）。

### **110. 什么是 Helm Chart 依赖管理 (`Chart.lock`)？**
**答案：** 在 `Chart.yaml` 中定义子 Chart，并在 `Chart.lock` 中锁定其确切的语义版本和 tarball 哈希值。

### **111. 什么是 Helm 值架构验证 (`values.schema.json`)？**
**答案：** 捆绑在 Helm Chart内的 JSON 架构文件，用于在模板渲染之前验证用户提供的 `values.yaml` 输入。

### **112. 什么是定制化？**
**答案：** 直接内置于 `kubectl` (`kubectl apply -k`) 中的无模板配置自定义工具，在基本 YAML 文件之上使用声明式覆盖。

### **113. 什么是 Kustomize 策略合并补丁？**
**答案：** 一种修补机制，可根据资源名称和键将覆盖 YAML 块合并到基本清单中，而不是覆盖数组。

### **114. 什么是 Kubernetes 自定义资源定义 (CRD)？**
**答案：** 一种 API 扩展机制，允许开发人员定义自定义对象类型（例如 `kind: KafkaTopic`），Kubernetes API Server 会像原生资源一样存储和管理这些对象。

### **115. 什么是 Kubernetes 自定义控制器（Operator模式）？**
**答案：** 将 CRD 与自定义控制循环相结合的软件模式，用于监视状态并执行特定于域的自动化（管理数据库故障转移、进行自动备份）。

### **116. 什么是 Operator 框架/Kubebuilder？**
**答案：** Go SDK 和脚手架工具提供代码生成器、Webhook 处理程序和用于编写生产 Kubernetes 运算符的控制器。

### **117. 什么是 Kubernetes 控制器中的领导者选举？**
**答案：** 一种共识机制，使用 `coordination.k8s.io` 中的 `Lease` API 对象来确保一次只有一个控制器管理器的活动副本执行协调循环。

### **118. 什么是 etcd 压缩和碎片整理？**
**答案：**
- **压缩：** 丢弃 etcd 存储中的历史修订日志。
- **碎片整理：** 回收磁盘空间并重新组织磁盘数据库页面，以防止达到 etcd 的 8GB 存储配额。

### **119. 什么是 Kubernetes API 版本控制（`v1alpha1`、`v1beta1`、`v1`）？**
**答案：**
- `alpha`：默认禁用；实验性的；可能会被删除，恕不另行通知。
- `beta`：默认启用；经过测试；保证架构向后兼容性，直到弃用为止。
- `v1`（GA）：稳定；长期支持和向后兼容性。

### **120. 什么是 Kubernetes 弃用政策？**
**答案：** 如果不弃用至少 12 个月（或连续 3 个次要版本），则无法删除稳定 API。

### **121. 什么是 API 服务器聚合层？**
**答案：** 允许通过在主 API 服务器后面注册独立的辅助 API 服务器（例如 Metrics 服务器）来扩展 Kubernetes API。

### **122. 什么是 Kubernetes 指标服务器？**
**答案：** 内存中、集群范围的资源使用数据（CPU、内存）聚合器，从 Kubelet 中抓取，由 `kubectl top` 和 HPA 消耗。

### **123. 什么是普罗米修斯运算符？**
**答案：** 使用 CRD（`ServiceMonitor`、`PrometheusRule`）在 Kubernetes 上自动部署和管理 Prometheus 监控堆栈的 Operator。

### **124. Prometheus Operator 中的 `ServiceMonitor` 是什么？**
**答案：** 一种声明式 CRD，根据 Kubernetes Service 的标签和端点发现并配置 Prometheus 抓取目标。

### **125. 什么是External Secrets Operator (ESO)？**
**答案：** 将外部系统（AWS Secrets Manager、HashiCorp Vault）中的机密同步到原生 Kubernetes `Secret` 资源的 Operator。

### **126. 什么是cert-manager？**
**答案：** 一个 Kubernetes 插件，可自动从 Let's Encrypt、HashiCorp Vault 和私有 PKI 颁发和续订 TLS 证书。

### **127. 什么是 Kubernetes 垃圾收集（级联删除）？**
**答案：** 删除所有者资源（Deployment）会通过 `ownerReferences` 自动删除其所有依赖子资源（ReplicaSet、Pod）的机制。

### **128. Kubernetes 中的终结器是什么？**
**答案：** 资源元数据中的预删除钩子可防止在外部清理操作（释放云存储）完成之前从 etcd 中删除对象。

### **129. 什么是 DaemonSet 滚动更新策略？**
**答案：** `RollingUpdate` 和 `maxUnavailable`（例如 `maxUnavailable: 1`）一次更新一个工作节点上的 DaemonSet Pod。

### **130. 什么是 Kubernetes Node Drain 与 Cordon？**
**答案：**
- **Cordon (`kubectl cordon`)：** 将节点标记为不可调度；现有的 Pod 仍保持运行。
- **Drain (`kubectl drain`)：** 封锁节点并安全地驱逐所有正在运行的 Pod（尊重 PDB），以便可以重新启动或终止节点。

### **131. 什么是 `kubectl exec` 与 `kubectl attach`？**
**答案：**
- **`exec`：** 在容器内启动一个*新*进程。
- **`attach`：** 将标准输入/输出流附加到*现有*正在运行的主进程（PID 1）。

### **132. 什么是 `kubectl port-forward`？**
**答案：** 建立从本地工作站端口到私有 Kubernetes 集群内特定 Pod 或 Service 端口的直接 TCP 隧道。

### **133. 什么是变更 Webhook 失败策略（`Ignore` 与 `Fail`）？**
**答案：**
- **`Ignore`：** 如果 Webhook 服务器无法访问，API 服务器无论如何都会接纳该资源。
- **`Fail`：** 如果 Webhook 无法访问，API 服务器将拒绝资源（安全准入控制器强制执行）。

### **134. 什么是 Kubernetes 优雅终止期 (`terminationGracePeriodSeconds`)？**
**答案：** Kubernetes 允许 Pod 在发送 `SIGTERM` 后彻底关闭（排空连接、完成事务），然后使用 `SIGKILL` 强行杀死它的时间（默认值：30 秒）。

### **135. 什么是 `preStop` 生命周期钩子？**
**答案：** 在发送 `SIGTERM` 信号*之前*在容器内执行的脚本或 HTTP 调用，用于启动优雅的连接排空。

### **136. 什么是 Kubernetes 服务端应用（SSA）？**
**答案：** 一种字段级管理机制，API Server 通过 `managedFields` 跟踪哪个控制器或用户拥有特定的 YAML 字段，防止意外的字段覆盖。

### **137. 什么是 Kubernetes 中的子路径卷挂载？**
**答案：** 将卷中的特定子目录或单个文件挂载到容器路径中，而不是挂载整个根卷目录。

### **138. 什么是 Kubernetes 投射卷？**
**答案：** 将多个卷源（Secrets、ConfigMaps、DownwardAPI、ServiceAccountTokens）组合到容器内的单个统一目录挂载中。

### **139. Kubernetes 中的 Downward API 是什么？**
**答案：** 通过环境变量或卷文件向应用程序公开 Pod 和容器元数据（Pod IP、节点名称、命名空间、资源限制）。

### **140. 什么是 Kubernetes 事件 (`kubectl get events`)？**
**答案：** 存储在 etcd 中的临时记录（保留 1 小时）捕获跨集群对象的生命周期状态更改、调度决策、警告和错误。

---

## 🔴 **第 3 部分：高级架构和生产故障排除（问题 141–250）**

### **141. 场景：Pod 卡在 `CrashLoopBackOff` 中。逐步完成诊断工作流程。**
**答案：**
1. 检查 Pod 状态并重启计数：`kubectl get pod <name> -o wide`。
2. 检查生命周期事件和退出代码：`kubectl describe pod <name>`。
3. 检查应用程序日志：`kubectl logs <name>`。
4. 如果容器立即崩溃，请检查之前的崩溃日志：`kubectl logs <name> --previous`。
5. 常见根本原因：缺少环境变量/机密、数据库连接超时、命令/入口点语法错误、初始化代码中未处理的异常。

### **142. 场景：Pod 以 `Exit Code 137` 终止。发生了什么以及如何解决它？**
**答案：**
- **原因：** 容器被 Linux 内核 Out-Of-Memory (OOM) Killer 发送的 `SIGKILL` ($128 + 9 = 137$) 杀死，因为物理内存使用量超出了 cgroup `limits.memory` 阈值。
- **诊断：** 通过 `kubectl describe pod` 进行验证（查找 `Last State: Terminated, Reason: OOMKilled`）。
- **修复：** 增加容器内存限制，修复 Java JVM 堆标志 (`-XX:MaxRAMPercentage=75.0`)，或使用连续分析工具分析应用程序内存泄漏。

### **143. 场景：Pod 以 `Exit Code 143` 终止。发生了什么？**
**答案：** 容器在滚动更新、节点排空或 HPA 缩减期间收到 Kubernetes 发送的优雅的 `SIGTERM` 信号 ($128 + 15 = 143$)，并在 `terminationGracePeriodSeconds` 窗口内干净地退出。

### **144. 场景：Pod 卡在 `ImagePullBackOff` / `ErrImagePull` 中。常见原因有哪些？**
**答案：**
1. 镜像标签不正确或镜像存储库 URL 中存在拼写错误。
2. 用于向私有镜像仓库进行身份验证的 `imagePullSecrets` 缺失或配置错误。
3. 网络超时或防火墙阻止从工作节点到镜像仓库的出口。
4. 达到公共 Docker Hub 速率限制（通过 ECR Pull Through Cache 修复）。

### **145. 场景：Pod 卡在 `Pending` 状态。如何确定原因？**
**答案：** 运行 `kubectl describe pod <name>` 并检查 `Events`：
1. **CPU / 内存不足：** 没有单个工作节点有足够的未预留容量来满足 Pod 的 `requests`。
2. **NodeAffinity / Taints：** Pod 缺乏对带污点工作节点的容忍度。
3. **PVC 未绑定：** PersistentVolumeClaim 无法绑定到任何可用的 PV 或 StorageClass 配置程序失败。
4. **NodeSelector 不匹配：** 没有节点与请求的标签匹配。

### **146. 场景：Pod 卡在 `Terminating` 状态几个小时。您如何安全地解决它？**
**答案：**
1. 检查是否阻塞 **终结器**：`kubectl get pod <name> -o jsonpath='{.metadata.finalizers}'`。
2. 检查 CSI 卷卸载是否挂在已失效的工作节点上。
3. 如果节点已死亡且卷安全，请删除终结器或强制删除：`kubectl delete pod <name> --grace-period=0 --force`。

### **147. 场景：解释 Kubernetes 中的 Linux `ndots:5` DNS 解析问题以及它如何导致延迟风暴。**
**答案：**
- 默认情况下，pod 内的 `/etc/resolv.conf` 设置为 `options ndots:5`。
- 如果查询的点少于 5 个（例如，`api.stripe.com` 有 2 个点），解析器将按顺序附加所有搜索域：
  1. `api.stripe.com.default.svc.cluster.local` (NXDOMAIN)
  2. `api.stripe.com.svc.cluster.local` (NXDOMAIN)
  3. `api.stripe.com.cluster.local` (NXDOMAIN)
  4. `api.stripe.com`（成功）
- **影响：** 每次外部查找生成 3 个失败的查询，压垮 CoreDNS。
- **修复：**部署**NodeLocal DNSCache**，在 pod `dnsConfig` 中设置 `ndots:2`，或附加尾随点 (`api.stripe.com.`)。

### **148. 场景：如何在滚动更新期间实现高吞吐量 HTTP 服务的零停机部署？**
**答案：**
1. **添加 `preStop` 睡眠：** 入口控制器需要 1-3 秒来更新 iptables 端点。添加 `preStop` 钩子 (`sleep 5`)，以便旧 Pod 在从端点删除时继续服务正在进行的请求。
2. **妥善处理 `SIGTERM`：** 确保应用程序进程拦截 `SIGTERM` 并耗尽活动 HTTP 连接。
3. **配置准确的就绪探测：** 确保就绪探测仅在连接排空开始后失败。
4. **调整部署策略：** 设置 `maxSurge: 25%` 和 `maxUnavailable: 0`。

### **149. 什么是 Istio Service Mesh？它的核心架构组件是什么？**
**答案：** 提供流量管理、零信任安全性 (mTLS) 和可观测性的开源服务网格：
- **`istiod`（控制平面）：** 翻译声明式路由规则并将证书分发给代理。
- **Envoy 代理（数据平面）：** 高性能 sidecar 代理拦截所有入站和出站网络流量。

### **150. 什么是 Istio Ambient Mesh？**
**答案：** 一种无 Sidecar 架构，将网格处理拆分为：
1. **`ztunnel`（零信任隧道）：** 每节点第 4 层守护进程处理双向 TLS 加密。
2. **Waypoint 代理：** 可选的每个命名空间 Envoy 实例处理第 7 层路由和授权，将内存开销减少 70% 以上。

### **151. Linkerd 是什么？它与 Istio 相比如何？**
**答案：** 用 Rust（数据平面微代理）和 Go（控制平面）编写的轻量级、超低延迟服务网格，与基于 Envoy 的网格相比，旨在实现简单性和最小的 CPU/内存占用。

### **152. 什么是 Cilium 服务网格？**
**答案：** Sidecarless 服务网格利用 Linux 内核 eBPF 直接在内核中管理第 7 层路由、mTLS 和可观测性，绕过第 4 层流量的用户空间代理跃点。

### **153. 什么是 Cilium Hubble？**
**答案：** 在 Cilium 和 eBPF 之上运行的可观测性平台，提供实时服务依赖关系图、网络流日志和 HTTP/DNS 延迟指标。

### **154. 什么是 Cilium Cluster Mesh？**
**答案：** 在网络层连接多个独立的 Kubernetes 集群，提供跨集群 pod IP 路由、全局服务发现、跨集群故障转移等功能。

### **155. 什么是 Kubernetes 控制平面高可用性？**
**答案：** 跨独立可用区运行至少 3 个堆叠主节点，部署高度可用的 `etcd` 仲裁，并在 API 服务器前面放置外部第 4 层负载均衡器 (NLB)。

### **156. 什么是 etcd 脑裂以及如何预防？**
**答案：** 网络分区将 etcd 节点隔离为两组，且两组都选出领导者，导致数据损坏。通过使用奇数个节点（3 或 5）并强制满足严格多数仲裁（$\lfloor N/2 \rfloor + 1$）来防止。

### **157. 什么是 etcd 快照和恢复过程？**
**答案：**
- **快照：** `etcdctl snapshot save /backup/etcd-snapshot.db`
- **恢复：** `etcdctl snapshot restore /backup/etcd-snapshot.db --data-dir=/var/lib/etcd-restored`

### **158. 什么是 Kubernetes API 优先级和公平性 (APF)？**
**答案：** 通过将传入请求分类为优先级和流模式、排队和丢弃非必要请求以保证关键控制循环继续运行，保护 API 服务器免受请求泛滥的影响。

### **159. 什么是 `kubelet` 证书轮换？**
**答案：** Kubelet 使用的客户端和服务器 TLS 证书自动续订，以便在到期前针对 API 服务器进行身份验证，并通过 CSR 进行管理。

### **160. 什么是自定义 Kubelet 配置 (`kubelet-config.yaml`)？**
**答案：** 管理系统资源预留（`--system-reserved`、`--kube-reserved`）、容器日志大小和逐出阈值的声明式配置文件。

### **161. 什么是系统和 kube 资源预留？**
**答案：**
- `system-reserved`：为操作系统守护进程（systemd、sshd、udev）保留 CPU 和 RAM。
- `kube-reserved`：为 Kubernetes 守护进程（kubelet、containerd）保留 CPU 和 RAM。
- *如果没有预留，应用程序 Pod 可能会消耗 100% 的节点 RAM，从而导致 kubelet 崩溃。*

### **162. 什么是 Kubernetes Pod 拓扑分布约束与 Pod 反亲和性？**
**答案：** 反亲和性是二元的（调度或不调度在同一节点上）；拓扑分布约束允许跨区域配置比例分布 (`maxSkew: 1`)。

### **163. 什么是卷快照（CSI 快照程序）？**
**答案：** Kubernetes CRD (`VolumeSnapshot`)，通过底层 CSI 驱动程序触发持久卷的时间点存储阵列快照。

### **164. 什么是 Kubernetes 中的卷扩展？**
**答案：** 如果 StorageClass 具有 `allowVolumeExpansion: true`，则动态增加现有 PersistentVolumeClaim 的容量 (`spec.resources.requests.storage: 100Gi`)。

### **165. 什么是通用临时卷？**
**答案：** 由动态卷配置程序支持的临时存储，动态卷配置程序为 Pod 创建专用预发布盘，并在 Pod 终止时自动删除它们。

### **166. 什么是 Kubernetes 静态机密加密？**
**答案：** 使用 KMS 提供商（AWS KMS、HashiCorp Vault）在 API 服务器上配置 `EncryptionConfiguration` 文件，以在写入 etcd 之前加密机密数据。

### **167. 什么是 Kubernetes 审核日志记录？**
**答案：** 按时间顺序的安全记录捕获向 API 服务器发出的每个请求（谁请求什么、何时、来自哪个 IP 以及是否获得授权）。

### **168. 什么是 `kube-bench`？**
**答案：** 一个开源工具，用于检查 Kubernetes 集群是否根据互联网安全中心 (CIS) Kubernetes 基准安全配置。

### **169. 什么是 `kube-hunter`？**
**答案：** 一种开源渗透测试工具，可在实时 Kubernetes 集群中寻找安全漏洞和暴露的端口。

### **170. 什么是通过 `hostPath` 卷挂载进行的容器逃逸？**
**答案：** 将主机根文件系统（`hostPath: /`）挂载到容器中，允许攻击者修改 `/etc/shadow`、在主机上安装 cron 后门或逃逸命名空间。

### **171. 什么是通过 Docker Socket Mount 进行容器逃逸？**
**答案：** 挂载 `/var/run/docker.sock` 后，容器内的代码可以命令主机 Docker 守护进程启动具有主机 root 访问权限的特权同级容器。

### **172. 什么是 Kubernetes 工作负载身份联合（AWS IRSA / GCP 工作负载身份 / Azure Pod 身份）？**
**答案：** 将 OIDC 签名的 ServiceAccount 令牌投射到 Pod 中，允许它们与云 STS 交换令牌以获取短期 IAM 凭证，而无需静态访问密钥。

### **173. 什么是 AWS EKS Pod Identity（新标准）？**
**答案：** AWS EKS 基于原生代理的身份映射，将 Kubernetes ServiceAccounts 直接绑定到 AWS IAM 角色，无需 OIDC 提供商信任配置。

### **174. Kubernetes 中的 Crossplane 是什么？**
**答案：** 一个将 Kubernetes 转变为通用控制平面的框架，允许平台团队使用原生 Kubernetes CRD 管理云基础设施（S3 存储桶、RDS 数据库）。

### **175. 什么是 `vcluster`（虚拟集群）？**
**答案：** 在底层主机集群的命名空间内运行完全隔离的虚拟 Kubernetes 控制平面，通过单独的 API 服务器和 CRD 支持提供多租户。

### **176. 什么是 Kubernetes 集群 API (CAPI)？**
**答案：** 一个 Kubernetes 子项目，使用声明式 API 跨 AWS、Azure、GCP 和 vSphere 自动配置、升级和操作多个 Kubernetes 集群。

### **177. 什么是 CoreDNS 插件架构？**
**答案：** `Corefile` 中配置的模块化插件（例如 `kubernetes`、`forward`、`cache`、`errors`、`health`）决定如何处理 DNS 请求。

### **178. 什么是 CoreDNS 自动缩放？**
**答案：** 根据集群中工作节点和核心的总数，使用 `cluster-proportional-autoscaler` 动态扩展 CoreDNS pod 副本。

### **179. 什么是 Kubernetes 入口路径类型（`Exact`、`Prefix`、`ImplementationSpecific`）？**
**答案：**
- `Exact`：精确匹配 URL 路径，区分大小写 (`/api/v1`)。
- `Prefix`：匹配共享前缀的 URL 路径（`/api` 匹配 `/api/users` 和 `/api/orders`）。

### **180. 什么是 Envoy 代理过滤器链？**
**答案：** 对 Envoy 中的每个网络连接执行的顺序处理阶段（TLS 检查器、HTTP 连接管理器、速率限制、RBAC、路由器）。

### **181. 什么是开放策略代理 (OPA) Gatekeeper Mutation Webhook？**
**答案：** 在提交时自动将所需的元数据（标签、注释、资源请求）注入到 Kubernetes 清单中。

### **182. 什么是 Kyverno 自动生成 Pod 策略？**
**答案：** 针对 Pod 的 Kyverno 规则会自动为更高级别的控制器（Deployments、StatefulSets、DaemonSets）生成相同的验证规则。

### **183. Kubernetes 开发中的 Telepresence 是什么？**
**答案：** 一种工具，可将本地工作站开发进程直接连接到远程 Kubernetes 集群网络，将集群流量代理到本地代码。

### **184. 什么是 Skaffold？**
**答案：** 一个 Google CLI 工具，可自动执行本地（Minikube/Kind）或远程 Kubernetes 集群的连续本地构建、推送和部署循环。

### **185. Kubernetes 的 Tilt 是什么？**
**答案：** 本地开发环境工具，可监控文件更改并直接对正在运行的 pod 执行快速多容器同步更新。

### **186. 什么是 Kind（Docker 中的 Kubernetes）？**
**答案：** 一种用于运行本地多节点 Kubernetes 集群的工具，其中每个节点都是一个 Docker 容器，在 CI 测试中大量使用。

### **187. 什么是 K3s？**
**答案：** 一个轻量级、完全合规的经过认证的 Kubernetes 发行版，打包为单个 $< 100\text{MB}$ 二进制文件，用 SQLite 替换 etcd 以进行边缘和 IoT 计算。

### **188. 什么是 MicroK8s？**
**答案：** 一个免运维的轻量级上游 Kubernetes 发行版，以 snap 软件包形式提供，适用于开发人员工作站和边缘设备。

### **189. 什么是 Minikube？**
**答案：** 本地单节点 Kubernetes 工具，设计用于在虚拟机或容器内运行的学习和本地测试。

### **190. 什么是 Kubernetes API 弃用生命周期？**
**答案：** API 是从 `v1alpha1` $\rightarrow$ `v1beta1` $\rightarrow$ `v1` 过渡的，在后续版本中最终删除之前，API 响应中会发出弃用警告。

### **191. Kubernetes 中的 `krew` 是什么？**
**答案：** `kubectl` 的官方插件管理器允许工程师发现和安装社区扩展（`kubectl ctx`、`kubectl ns`、`kubectl neat`）。

### **192. 什么是 `k9s`？**
**答案：** 基于终端的 UI，提供实时仪表板来监控、管理和调试 Kubernetes 集群资源。

### **193. 什么是 `kubecolor`？**
**答案：** `kubectl` 的包装器，为 Pod、服务和事件的 CLI 终端输出着色，以提高可读性。

### **194. 什么是 Karpenter 节点到期 (`ttlSecondsUntilExpired`)？**
**答案：** 在定义的寿命（例如 30 天）后自动终止并回收工作节点，以强制执行操作系统安全修补。

### **195. 什么是Karpenter中断预算？**
**答案：** 限制 Karpenter 在自愿集群优化期间可以同时终止或合并的节点数量的策略。

### **196. 什么是 Kubernetes 双栈网络？**
**答案：** 将 IPv4 和 IPv6 地址分配给整个集群中的 Pod 和服务。

### **197. 什么是 MetalLB？**
**答案：** 用于在本地运行的 Kubernetes 集群的裸机负载均衡器实现，无需云提供商 LoadBalancer 集成。

### **198. 什么是 Cilium BGP 控制平面？**
**答案：** 允许 Cilium 直接向物理数据中心架顶式 (ToR) BGP 路由器通告 Pod 和服务 CIDR IP 块。

### **199. 什么是 Kubernetes CSI 卷克隆？**
**答案：** 创建一个新的 PersistentVolume，其中填充了同一存储阵列上现有 PVC 的精确数据副本。

### **200. 什么是 Kubernetes CSI 临时内联卷？**
**答案：** 直接在 `spec.volumes` 块内附加临时存储，无需独立的 PVC 清单。

### **201. 场景：您部署了新版本的应用程序，CPU 使用率飙升至 100%，导致 pod 崩溃。您如何进行故障排查？**
**答案：**
1. 检查 HPA 和部署事件：`kubectl describe hpa <name>`。
2. 从运行中的 Pod 获取 CPU 性能剖析数据或线程转储：`kubectl exec -it <pod> -- jstack 1`，或使用持续性能剖析工具（Pyroscope）。
3. 立即回滚部署：`kubectl rollout undo deployment/<name>`。
4. 调查根本原因：无限循环、未索引的数据库查询持有锁或正则表达式回溯。

### **202. 场景：CoreDNS Pod 因 `OOMKilled` 崩溃。如何恢复并永久修复？**
**答案：**
1. 扩大 `kube-dns` 部署中的 CoreDNS 内存限制。
2. 启用 **NodeLocal DNSCache** DaemonSet 以吸收工作节点上 80% 的 DNS 查询。
3. 部署 `cluster-proportional-autoscaler` 以根据集群节点数量动态扩展 CoreDNS 副本。
4. 修复应用程序 PodSpecs 中的 `ndots:5` 配置。

### **203. 场景：工作节点间歇性地耗尽 `/var/lib/containerd` 上的磁盘空间。你如何解决这个问题？**
**答案：**
1. 立即清理未使用的镜像：`crictl rmi --prune`。
2. 在`kubelet-config.yaml`中配置镜像垃圾收集阈值：
   ```yaml
   imageGCHighThresholdPercent: 80
   imageGCLowThresholdPercent: 65
   ```
3. 设置容器日志轮转限制：`containerLogMaxSize: 50Mi` 和 `containerLogMaxFiles: 3`。

### **204. 场景：开发人员意外删除了生产命名空间。 Kubernetes 的行为如何以及如何防止这种情况发生？**
**答案：**
- **行为：** Kubernetes 会通过级联删除，删除该命名空间内的*所有*资源（Pod、Service、PVC、Secret）。
- **预防：**
  1. 通过 RBAC 拒绝 `delete namespaces`。
  2. 强制执行 Kyverno / OPA Gatekeeper 验证准入 Webhook，阻止生产命名空间的命名空间删除。
  3. 通过 Crossplane/Terraform 在关键云资源上设置 `deletionProtection: true`。

### **205. 场景：节点之间 Pod 间通信失败，但同一节点上的 Pod 之间通信正常。根本原因是什么？**
**答案：**
1. **安全组/防火墙：** 云安全组正在阻止跨节点封装流量（Geneve/VXLAN 端口 6081 或 8472）。
2. **CNI 节点路由：** 主机上的 CNI 覆盖路由表配置错误或缺少到对等节点 Pod CIDR 的路由条目。
3. **MTU 不匹配：** 覆盖网络 MTU（1450 字节）超过主机网络 MTU（1500 字节），从而丢弃分段数据包。

### **206. 场景：Kubernetes API 服务器响应 HTTP 429 Too Many Requests。您如何进行故障排查？**
**答案：**
1. 检查 Prometheus 中的 API 优先级和公平性指标 (`apiserver_flow_control_rejected_requests_total`)。
2. 识别行为不当的微服务或有缺陷的控制器，在没有通知者/观察者的情况下在紧密循环中轮询 API。
3. 扩展 API Server 副本并调整 `max-requests-inflight` 设置。

### **207. 场景：如果`etcd`磁盘写入延迟超过10ms会发生什么？**
**答案：** etcd Leader 心跳超时，触发频繁的 Leader 选举，失去共识，导致 API Server 请求挂起，Kubelet 状态更新失败。需要专用的高 IOPS NVMe 存储。

### **208. 场景：如何在零停机的情况下将 1,000 个工作负载从旧版 Ingress 迁移到 Kubernetes Gateway API？**
**答案：**
1. 部署网关 API CRD 和网关控制器（Envoy Gateway / Cilium）。
2. 部署共享相同外部负载均衡器 IP 或 DNS 的 `Gateway` 实例。
3. 与现有 `Ingress` 资源一起增量部署 `HTTPRoute` 资源。
4. 使用 Route 53 加权记录逐渐转移 DNS 流量。
5. 在网关 API 上验证 100% 流量后，停用 Ingress 资源。

### **209. 场景：如何对日志未显示任何内容并且进程立即终止的 pod 进行故障排除？**
**答案：**
1. 使用交互式覆盖运行：`kubectl run debug --image=<image> -it -- /bin/sh`。
2. 检查退出代码：`kubectl describe pod <name>`（查找退出代码 127 = 缺少二进制文件，或退出代码 126 = 权限被拒绝）。
3. 验证库依赖性 (`ldd binary_name`)。

### **210. 场景：如何安全地轮换所有 Kubernetes 集群 TLS 证书？**
**答案：**
1. 在控制平面节点上：`kubeadm certs check-expiration`。
2. 更新证书：`kubeadm certs renew all`。
3. 重新启动控制平面静态 Pod（`kube-apiserver`、`kube-controller-manager`、`kube-scheduler`）。
4. 使用更新的客户端凭据更新 `~/.kube/config`。

### **211. 什么是 Kubernetes 节点问题检测器 (NPD)？**
**答案：** 一个 DaemonSet，用于监视节点健康问题（内核死锁、损坏的文件系统、硬件错误）并将其作为节点状况报告给 API 服务器。

### **212. 什么是 Kube-Janitor？**
**答案：** 一个清理控制器，根据 TTL 注释 (`janitor/ttl: 7d`) 自动删除过期、孤立或非生产 Kubernetes 资源。

### **213. Kubernetes 的 Popeye 是什么？**
**答案：** 集群清理 CLI 工具，可扫描活动集群并报告错误配置、死资源和过度分配的请求。

### **214. 什么是 Kubernetes 的 Reloader？**
**答案：** 一个控制器，可自动监视 ConfigMap 和 Secret，并在 Secret 值发生更改时触发依赖部署的滚动重启。

### **215. Kubernetes 中的 Goldilocks 是什么？**
**答案：** 在推荐模式下使用 VPA 来生成最佳 CPU 和内存资源请求/限制基线的实用程序。

### **216. 什么是 Kubernetes Descheduler？**
**答案：** 集群优化器会驱逐不再满足调度标准（例如，节点利用率不足、亲和性规则损坏、Pod 数量过多）的正在运行的 Pod，以便调度程序可以平衡它们。

### **217. 什么是 Kubernetes Chaos Mesh？**
**答案：** Kubernetes 的云原生混沌工程平台，通过 CRD 注入故障（杀死 pod、增加网络延迟、破坏 I/O）。

### **218. 什么是 Kube-State-Metrics（KSM）？**
**答案：** 一个附加组件，用于侦听 Kubernetes API 服务器并生成有关对象运行状况和状态（部署副本、pod 阶段、资源限制）的 Prometheus 指标。

### **219. 什么是 KubeClustered 与主机网络模式？**
**答案：** 标准 Pod 从 CNI 获取隔离的私有 IP；主机网络 Pod (`hostNetwork: true`) 直接绑定到主机操作系统网络接口，绕过 CNI 虚拟化。

### **220. 什么是 Kubernetes 容器运行时类 (`RuntimeClass`)？**
**答案：** 允许同一集群中的不同 Pod 使用不同容器运行时的功能（例如，标准 Pod 使用 `runc`，不受信任的 Pod 使用 `gVisor` / `kata`）。

### **221. Kubernetes Pod 中的 Sysctl 是什么？**
**答案：** 通过 `spec.securityContext.sysctls` 配置每个 pod 命名空间（例如 `net.core.somaxconn=1024`）的内核参数。

### **222. 什么是 Kubernetes 卷绑定模式（`Immediate` 与 `WaitForFirstConsumer`）？**
**答案：**
- `Immediate`：PV 在 PVC 创建后立即配置。
- `WaitForFirstConsumer`：*只有*使用该 PVC 的 Pod 被调度后，才创建 PV，确保在 Pod 所在的可用区创建存储卷。

### **223. 什么是 Kubernetes 存储拓扑感知？**
**答案：** 确保 CSI 存储驱动程序在与计划工作节点匹配的确切云可用区中分配块存储卷。

### **224. 什么是 Kubernetes 临时存储请求/限制？**
**答案：** 设置容器可写层和emptyDir卷（`ephemeral-storage: 2Gi`）的请求和限制，以防止pod填充节点根磁盘。

### **225. 什么是 Kubernetes Secret Store CSI 驱动程序？**
**答案：** CSI 驱动程序，可将 AWS Secrets Manager、Azure Key Vault 或 HashiCorp Vault 中的机密作为内存文件直接装载到 pod 文件系统中，而不将其存储在 etcd 中。

### **226. 什么是 Kubernetes 自定义资源转换 Webhook？**
**答案：** 一个 Webhook，可在 API 读/写期间即时在不同架构版本（例如 `v1alpha1` $\rightarrow$ `v1`）之间转换自定义资源。

### **227. Kubernetes Go SDK 中的动态客户端与类型化客户端是什么？**
**答案：**
- **类型化客户端 (`clientset`)：** 使用已编译的静态 Kubernetes Go 结构。
- **动态客户端：** 使用非结构化 JSON 对象 (`unstructured.Unstructured`)，这对于管理任意 CRD 至关重要。

### **228. Kubernetes 控制器中的 Informer / SharedInformer 是什么？**
**答案：** API Server 对象的本地内存缓存，用于监视 etcd 事件并触发事件处理程序回调（`OnAdd`、`OnUpdate`、`OnDelete`），而无需轮询 API Server。

### **229. 控制器开发中的 Kubernetes Workqueue 是什么？**
**答案：** 一个线程安全、具有限速能力的队列，用于缓冲调谐请求，并对同一对象键的多次更新进行去重。

### **230. 什么是 Kubernetes 中的协调循环？**
**答案：** 幂等函数：`Reconcile(Request) -> (Result, error)` 将当前集群状态与 Git/CRD 中的所需状态进行比较，并执行 CRUD 操作以使它们保持一致。

### **231. 什么是乐观并发控制 (`resourceVersion`)？**
**答案：** etcd 中的每个对象都有一个 `resourceVersion`。更新对象时，如果客户端的 `resourceVersion` 与 etcd 的当前版本不匹配（HTTP 409 冲突），API Server 将拒绝写入。

### **232. 什么是 Kubernetes 控制循环中的最终一致性？**
**答案：** 控制器不期望立即状态同步；他们不断地重试失败的操作，直到系统达到所需的状态。

### **233. 什么是 Kubernetes 子资源（`/status`、`/scale`）？**
**答案：** 用于更新对象的特定部分的专用 API 端点（例如，更新 `/status` 不会触发规范变更准入 Webhooks）。

### **234. 什么是 Kubernetes OwnerReferences 和 BlockOwnerDeletion？**
**答案：** 将子对象指向其父控制器的元数据，确保垃圾收集在删除父部署时删除子 pod。

### **235. 什么是无头服务 SRV 记录？**
**答案：** CoreDNS 返回 `SRV` 记录，其中包含 Headless Service 中支持 Pod 的每个指定端口的端口号和主机名。

### **236. 什么是 Kubernetes 服务会话亲和性 (`ClientIP`)？**
**答案：** 在可配置的超时持续时间 (`sessionAffinityConfig.clientIP.timeoutSeconds`) 内将来自同一客户端 IP 的请求定向到同一后备 Pod 副本。

### **237. 什么是外部流量策略（`Cluster` 与 `Local`）？**
**答案：**
- `Cluster`（默认）：接收流量 SNAT 数据包并转发到运行支持 Pod 的任何节点的节点（额外的网络跃点，掩盖客户端 IP）。
- `Local`：节点*仅*将流量路由到同一节点上的本地 Pod（保留客户端源 IP、零额外跃点、需要运行状况检查节点端口）。

### **238. 什么是 Kubernetes 流量分布 (`PreferClose`)？**
**答案：** 将 Service 流量路由到拓扑上距离调用者最近的端点（同一节点 $\rightarrow$ 同一可用区 $\rightarrow$ 同一区域），尽可能降低跨可用区数据传输成本。

### **239. 什么是 Kubernetes IPAM（IP 地址管理）？**
**答案：** CNI 插件中的子系统负责为节点和 Pod 分配和跟踪可用的 IP 地址块。

### **240. 什么是 AWS VPC CNI 前缀委派？**
**答案：** 为每个 ENI 分配 IPv4 `/28` 子网（16 个 IP），而不是单独的辅助 IP，将每个 EC2 实例的最大 Pod 数量增加 4 倍以上。

### **241. 什么是 Azure CNI 与 Kubenet？**
**答案：**
- **Azure CNI：** 每个 Pod 从 Azure VNet 获取真实 IP（速度快，但消耗大量 VNet CIDR 空间）。
- **Kubenet：** Pod 在 NAT 后获得私有 IP； Azure 路由表中配置的路由。

### **242. 什么是 Calico CNI eBPF 数据平面？**
**答案：** 用高性能 eBPF 程序替换标准 Linux iptables 路由，提供原生 WireGuard 加密和可扩展的 NetworkPolicies。

### **243. 什么是 Cilium 透明加密 (WireGuard)？**
**答案：** 使用内核 WireGuard 自动加密所有节点到节点和 Pod 到 Pod 的网络流量，边车代理开销为零。

### **244. 什么是 Kubernetes 节点自动缩放过度配置？**
**答案：** 使用低 `PriorityClass` 运行虚拟暂停 Pod，以保留备用计算容量。当真正的 Pod 调度时，它们会抢占暂停的 Pod，立即启动，同时节点在后台扩展。

### **245. Karpenter 中的 Kubernetes 混合实例策略是什么？**
**答案：** 配置 Karpenter 以跨 Spot 和按需池动态混合不同的 EC2 实例类型、大小和代数，以最大限度地提高可用性并最大限度地降低成本。

### **246. 什么是 Kubernetes 多集群服务发现 (MCS API)？**
**答案：** 标准化的 Kubernetes API（`ServiceExport`、`ServiceImport`）允许集群 A 中的服务使用 `my-svc.my-ns.svc.clusterset.local` 发现集群 B 中的服务并与之通信。

### **247. 什么是 Submariner 多集群网络？**
**答案：** 一种开源工具，可在跨云和数据中心的不同 Kubernetes 集群中的 Pod 之间创建直接的 IPsec/WireGuard VPN 隧道。

### **248. 什么是使用 Sigstore 进行 Kyverno 镜像签名验证？**
**答案：** 准入策略规则，用于在允许 pod 调度之前根据 Rekor 透明度日志验证容器镜像加密签名。

### **249. 什么是 Falco eBPF 系统调用监控？**
**答案：** CNCF 安全工具，可拦截内核系统调用（`execve`、`openat`、`socket`）以检测容器内的异常运行时行为（shell 生成、权限提升）。

### **250. 什么是 Kubernetes 硬多租户架构？**
**答案：** 结合 **`vcluster`**（隔离的控制平面）、**Cilium NetworkPolicies**（隔离的 L3-L7 网络）、**gVisor / Kata 容器**（沙盒内核运行时）和 **ResourceQuotas** 在共享物理集群上安全地运行不受信任的多租户工作负载。
