# **自动化与脚本 - DevOps 面试题（200 题）**

欢迎阅读**自动化与脚本**专题全集，包含 **200 道全面的面试题及详细答案**，涵盖生产环境 Bash（`set -euo pipefail`、`trap`、`jq`、`yq`、`flock`）、面向 DevOps 的 Python（`boto3`、Kubernetes 官方 SDK、Prometheus 采集器）、面向 DevOps 的 Go、CLI 工具开发及自动化运维操作手册。

---

## 🟢 **第一部分：生产环境 Bash 脚本基础（第 1–60 题）**

### **1. 为什么 `set -euo pipefail` 被视为生产环境 Bash 脚本的黄金标准？**
**答案：**
默认情况下，Bash 会忽略错误，将未定义变量视为空字符串，并且仅检查管道中最后一个命令的退出状态。
- **`-e`（`errexit`）：** 任意命令返回非零退出状态时立即退出。
- **`-u`（`nounset`）：** 引用未定义变量时立即退出。
- **`-o pipefail`：** 确保管道（例如 `cmd1 | cmd2`）中**任意**命令返回非零状态时，整个管道失败，防止管道错误被掩盖。

### **2. 如何使用 `trap` 在 Bash 中处理清理和信号捕获？**
**答案：**
`trap` 命令注册清理函数，在脚本退出或收到中断信号（`SIGINT`、`SIGTERM`、`EXIT`）时执行：
```bash
#!/usr/bin/env bash
set -euo pipefail

TEMP_DIR=$(mktemp -d /tmp/deploy_XXXXXX)

cleanup() {
    local exit_code=$?
    echo "[INFO] Cleaning up ${TEMP_DIR} (Exit code: ${exit_code})..."
    rm -rf "${TEMP_DIR}"
}
trap cleanup EXIT INT TERM
```

### **3. 比较 Bash 中的单引号 `' '` 与双引号 `" "`。**
**答案：**
- **单引号（`' '`）：** 保留内部每个字符的字面值，禁用变量展开（`$VAR`）和命令替换（`$(cmd)`）。
- **双引号（`" "`）：** 启用变量展开（`$VAR`）、命令替换（`$(cmd)`）和算术求值，同时保留空白并避免单词分割。

### **4. 如何在 Bash 中使用 `jq` 解析和过滤 JSON？**
**答案：**
```bash
# 1. 从 Kubernetes 输出提取处于 'Running' 状态的 Pod 名称
kubectl get pods -n production -o json | jq -r \
  '.items[] | select(.status.phase=="Running") | .metadata.name'

# 2. 提取嵌套的数据库主机
echo '{"db": {"host": "10.0.0.1"}}' | jq -r '.db.host'

# 3. 构造动态 JSON 载荷
jq -n --arg env "prod" --arg ver "1.2.0" '{environment: $env, version: $ver}'
```

### **5. 如何在 CLI 中使用 `yq` 安全地修改 YAML 文件？**
**答案：**
```bash
# 1. 原地更新副本数
yq eval '.spec.replicas = 5' -i deployment.yaml

# 2. 提取容器镜像名称
IMAGE=$(yq eval '.spec.template.spec.containers[0].image' deployment.yaml)
```

### **6. 比较 Bash 中的 `[[ ... ]]` 与 `[ ... ]`。**
**答案：**
- **`[ ... ]`（POSIX 测试）：** 较早的标准；空变量容易引发单词分割，逻辑运算符（`-a`、`-o`）需要转义。
- **`[[ ... ]]`（扩展测试）：** 支持正则匹配（`=~`），逻辑运算符（`&&`、`||`）无需转义，且不会对未设置的变量进行单词分割。

### **7. 解释常见的 Linux / Bash 退出码。**
**答案：**
- `0`：成功。
- `1`：一般错误。
- `2`：Shell 内置命令使用错误（语法错误）。
- `126`：调用的命令无法执行（权限被拒绝）。
- `127`：找不到命令。
- `130`：脚本被 `Ctrl+C` 终止（`SIGINT` = $128 + 2$）。
- `137`：进程被强制杀死（`SIGKILL` = $128 + 9$，常见于 OOMKilled）。
- `143`：进程被优雅终止（`SIGTERM` = $128 + 15$）。

### **8. 如何在 Bash 中使用 `xargs` 并行运行命令？**
**答案：**
```bash
cat urls.txt | xargs -n 1 -P 4 curl -O
```
- `-n 1`：每次调用命令传入一个参数。
- `-P 4`：最多同时运行 4 个并行进程。

### **9. 为什么 DevOps 自动化脚本必须使用 Python `venv`？**
**答案：** 创建具有独立包依赖的隔离环境，防止工具间版本冲突，避免污染系统 Python 包（`/usr/lib/python`），否则可能破坏操作系统包管理器（`apt`/`dnf`）。

### **10. 什么是 `boto3`？它的凭证解析优先级是什么？**
**答案：** AWS 官方 Python SDK。
**身份验证优先级：**
1. 显式传给 `boto3.client(..., aws_access_key_id=...)` 的凭证。
2. 环境变量（`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN`）。
3. 共享凭证文件（`~/.aws/credentials`）。
4. AWS 服务账户 IAM 角色（IRSA）/ ECS 任务角色 / EC2 实例元数据（`IMDSv2`）。

### **11. 比较 `boto3.client` 与 `boto3.resource`。**
**答案：**
- **`boto3.client`：** 底层接口，与 AWS REST API 一一对应，返回原始字典；速度更快并支持全部 AWS 服务。
- **`boto3.resource`：** 高层面向对象抽象（`s3.Bucket('b').objects.all()`）；语法更简洁，但并非支持所有新服务。

### **12. 如何在 Python 中使用 `argparse` 解析 CLI 参数？**
**答案：**
```python
import argparse
parser = argparse.ArgumentParser(description="Audit AWS snapshots")
parser.add_argument("--retention-days", type=int, default=30)
parser.add_argument("--dry-run", action="store_true")
args = parser.parse_args()
print(f"Retention: {args.retention_days}, Dry run: {args.dry_run}")
```

### **13. 比较 Python 中的 `os.system()`、`subprocess.run()` 和 `subprocess.Popen()`。**
**答案：**
- **`os.system()`：** 旧式接口；在子 Shell 中执行，易受 Shell 注入攻击。
- **`subprocess.run()`：** 同步执行；捕获 stdout/stderr 和返回码。
- **`subprocess.Popen()`：** 异步、非阻塞地执行进程，用于流式读取实时输出。

### **14. 如何在 Python 中安全地读取和解析环境变量？**
**答案：**
```python
import os
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO") # 回退默认值
DATABASE_URL = os.environ["DATABASE_URL"]    # 必填（否则抛出 KeyError）
```

### **15. 如何在 Python 中使用 `PyYAML` 安全地解析和写入 YAML？**
**答案：**
```python
import yaml
with open("config.yaml", "r") as f:
    config = yaml.safe_load(f) # 始终使用 safe_load，防止代码执行！
config["replicas"] = 5
with open("config.yaml", "w") as f:
    yaml.dump(config, f, default_flow_style=False)
```

### **16. 如何在 Python 中实现带指数退避的重试逻辑？**
**答案：**
```python
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type
import requests

@retry(stop=stop_after_attempt(5), wait=wait_exponential(multiplier=1, min=2, max=10))
def fetch_api_data(url: str):
    res = requests.get(url, timeout=5)
    res.raise_for_status()
    return res.json()
```

### **17. 如何仅用 Bash、不依赖外部工具检查远程服务器端口是否开放？**
**答案：**
```bash
if timeout 2 bash -c "</dev/tcp/10.0.0.1/5432" &>/dev/null; then
    echo "Port 5432 OPEN"
else
    echo "Port 5432 CLOSED"
fi
```

### **18. 如何在 Linux 中查找并删除超过 $N$ 天的文件？**
**答案：**
```bash
find /var/log/app/ -type f -name "*.log" -mtime +14 -delete
```

### **19. 比较 `awk`、`sed` 与 `grep`。**
**答案：**
- **`grep`：** 使用正则表达式进行模式匹配和行过滤。
- **`sed`：** 用于文本转换和替换的流编辑器（`sed -i 's/old/new/g' file`）。
- **`awk`：** 处理结构化列数据的文本处理语言（`awk '{print $1, $9}' access.log`）。

### **20. 什么是 Shebang（`#!/usr/bin/env bash`）？**
**答案：** 告诉 Linux 内核应调用哪个解释器。推荐使用 `#!/usr/bin/env bash`，因为它会从用户的 `$PATH` 中动态查找 `bash`。

### **21. 如何在 Bash 中使用 `flock` 实现可靠的文件锁？**
**答案：**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOCK_FILE="/var/lock/backup_job.lock"
exec 200>"${LOCK_FILE}"

if ! flock -n 200; then
    echo "[WARN] Another instance is running. Exiting."
    exit 1
fi
echo "[INFO] Running backup..."
```

### **22. 如何在 Bash 中逐行读取大文件而不耗尽内存？**
**答案：**
```bash
while IFS= read -r line || [[ -n "$line" ]]; do
    echo "Processing line: ${line}"
done < "large_access_log.txt"
```

### **23. 如何在 Bash 中安全地传递多行字符串和 heredoc，并避免变量展开？**
**答案：**
给分隔符加引号（`'EOF'`）即可禁用变量展开：
```bash
cat <<'EOF' > /tmp/template.sh
echo "Generated at $(date) for user $USER"
EOF
```

### **24. 如何使用 Python `asyncio` 和 `asyncssh` 在 50 台服务器上并发执行远程命令？**
**答案：**
```python
import asyncio
import asyncssh

async def run_cmd(host: str, cmd: str):
    async with asyncssh.connect(host, username="ubuntu", known_hosts=None) as conn:
        res = await conn.run(cmd)
        print(f"[{host}] {res.stdout.strip()}")

async def main(hosts):
    await asyncio.gather(*(run_cmd(h, "uptime") for h in hosts))

asyncio.run(main([f"10.0.0.{i}" for i in range(1, 50)]))
```

### **25. 如何在 Python 中使用 `hvac` 与 HashiCorp Vault 交互？**
**答案：**
```python
import hvac, os
client = hvac.Client(url="https://vault.company.com:8200", token=os.environ["VAULT_TOKEN"])
res = client.secrets.kv.v2.read_secret_version(mount_point="secret", path="prod/db")
password = res["data"]["data"]["password"]
```

### **26. 什么是 Python 生成器（`yield`）？为什么它对 GB 级日志文件至关重要？**
**答案：** 生成器按需计算元素（惰性求值），而不是在内存中分配整个列表：
```python
def stream_logs(filepath):
    with open(filepath, "r") as f:
        for line in f:
            if "ERROR 500" in line:
                yield line.strip()
```

### **27. 如何编写接受命名参数标志的 Bash 函数？**
**答案：**
```bash
deploy() {
    local env="" ver=""
    while [[ $# -gt 0 ]]; do
        case "$1" in
            -e|--env) env="$2"; shift 2 ;;
            -v|--ver) ver="$2"; shift 2 ;;
            *) echo "Unknown: $1"; return 1 ;;
        esac
    done
    echo "Deploying ${ver} to ${env}"
}
deploy --env production --ver v2.0.1
```

### **28. 如何使用 `jq` 将 Bash 数组转换为 JSON？**
**答案：**
```bash
REGIONS=("us-east-1" "us-west-2" "eu-west-1")
printf '%s\n' "${REGIONS[@]}" | jq -R . | jq -s .
# 输出： ["us-east-1", "us-west-2", "eu-west-1"]
```

### **29. 如何在 Python 中计算文件的 SHA256 校验和？**
**答案：**
```python
import hashlib
def get_sha256(filepath):
    sha = hashlib.sha256()
    with open(filepath, "rb") as f:
        while chunk := f.read(8192):
            sha.update(chunk)
    return sha.hexdigest()
```

### **30. 如何实时调试 Bash 脚本？**
**答案：** 运行 `bash -x script.sh`，或在特定代码块前后使用 `set -x`（启用跟踪）和 `set +x`（禁用跟踪）。

### **31. 什么是 Python `dataclass`？为什么用它表示基础设施模型？**
**答案：** 自动生成 `__init__`、`__repr__` 和 `__eq__` 方法：
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Instance:
    instance_id: str
    ip: str
    cores: int
```

### **32. 用于配置校验的 `pydantic` 是什么？**
**答案：** 对环境变量执行严格的数据校验和类型转换：
```python
from pydantic_settings import BaseSettings
class Settings(BaseSettings):
    db_host: str
    db_port: int = 5432
```

### **33. 如何在 Python 中实现令牌桶限流器？**
**答案：**
```python
import time
class RateLimiter:
    def __init__(self, rate: int):
        self.interval = 1.0 / rate
        self.last = 0.0
    def wait(self):
        diff = time.time() - self.last
        if diff < self.interval:
            time.sleep(self.interval - diff)
        self.last = time.time()
```

### **34. 如何清洗 Bash 脚本中的用户输入以防止 Shell 注入？**
**答案：** 使用正则表达式限制输入白名单，并避免 `eval`：
```bash
if [[ ! "${INPUT}" =~ ^[a-zA-Z0-9_-]+$ ]]; then
    echo "[ERROR] Invalid input." >&2; exit 1
fi
```

### **35. 如何在 Python 中使用 `Click` 构建 CLI 工具？**
**答案：**
```python
import click
@click.command()
@click.option("--env", required=True, type=click.Choice(["dev", "prod"]))
def deploy(env):
    click.echo(f"Deploying to {env}...")
if __name__ == "__main__":
    deploy()
```

### **36. 什么是 Python `asyncio` 和事件循环？**
**答案：** 管理异步任务的单线程并发框架。当 I/O 操作开始（`await`）时，协程将控制权交还事件循环，以执行其他任务。

### **37. 如何使用 `tracemalloc` 分析 Python 内存消耗？**
**答案：**
```python
import tracemalloc
tracemalloc.start()
# 工作负载
cur, peak = tracemalloc.get_traced_memory()
print(f"Peak: {peak / 10**6:.2f} MB")
tracemalloc.stop()
```

### **38. Python 中的 `shutil` 是什么？**
**答案：** 高层文件操作模块（`shutil.copytree()`、`shutil.rmtree()`、`shutil.disk_usage()`）。

### **39. Python 中的 `pathlib` 是什么？**
**答案：** 面向对象的文件系统路径操作库，用于替代旧式 `os.path`。

### **40. Python `logging` 模块的最佳实践是什么？**
**答案：** 集中配置处理器、格式器和日志级别；避免在生产代码中使用 `print()`。

### **41. 什么是 Bash 参数展开的默认值（`${VAR:-default}`）？**
**答案：** 如果 `VAR` 未设置或为空，则使用 `default`，但不修改 `VAR`。

### **42. 什么是 Bash 参数展开的默认值赋值（`${VAR:=default}`）？**
**答案：** 如果 `VAR` 未设置或为空，则使用 `default`，并将 `default` 赋给 `VAR`。

### **43. 什么是 Bash 参数展开的错误检查（`${VAR:?error_msg}`）？**
**答案：** 如果 `VAR` 未设置或为空，则显示 `error_msg` 并退出脚本。

### **44. 什么是 Bash 字符串长度（`${#VAR}`）？**
**答案：** 返回 `VAR` 中字符串的字符长度。

### **45. 什么是 Bash 字符串截取（`${VAR:offset:length}`）？**
**答案：** 从 `offset` 位置提取指定 `length` 长度的子字符串。

### **46. 什么是 Bash 字符串替换（`${VAR//pattern/replacement}`）？**
**答案：** 将 `VAR` 中所有匹配 `pattern` 的内容替换为 `replacement`。

### **47. 什么是 Bash 子 Shell（`( cd /tmp && ls )`）？**
**答案：** 圆括号内的命令在隔离的子 Shell 中执行；工作目录的变化不会影响父 Shell。

### **48. 什么是 Bash 命令分组（`{ cd /tmp; ls; }`）？**
**答案：** 花括号内的命令在当前 Shell 上下文中执行，不创建子 Shell。

### **49. 什么是进程替换（`diff <(cmd1) <(cmd2)`）？**
**答案：** 将命令输出连接到临时文件描述符（`/dev/fd/63`），以文件形式将输出传给需要文件参数的程序。

### **50. 什么是标准 I/O 重定向（`2>&1`）？**
**答案：** 将标准错误（文件描述符 2）重定向到标准输出（文件描述符 1）。

### **51. Linux 中的 `/dev/null` 是什么？**
**答案：** 丢弃所有写入数据的伪设备文件（黑洞），读取时返回 EOF。

### **52. 什么是 Python `requests.Session`？**
**答案：** 在多个请求之间复用底层 TCP 连接（HTTP Keep-Alive），显著提升 REST API 吞吐量。

### **53. 什么是 Python `concurrent.futures.ThreadPoolExecutor`？**
**答案：** 通过线程池并发执行 I/O 密集型任务的高层接口。

### **54. 比较 Python `multiprocessing` 与 `threading`。**
**答案：** `threading` 受全局解释器锁（GIL）限制，适合 I/O 任务；`multiprocessing` 创建独立操作系统进程，适合 CPU 密集型任务。

### **55. 什么是 Python `functools.lru_cache`？**
**答案：** 根据参数在内存中缓存高开销函数返回值的装饰器。

### **56. 什么是 Python `contextlib.contextmanager`？**
**答案：** 允许使用生成器创建自定义 `with` 语句上下文管理器的装饰器。

### **57. 什么是 `cron` 语法（`* * * * *`）？**
**答案：** 5 个字段：分钟（0-59）、小时（0-23）、月中的日期（1-31）、月份（1-12）、星期（0-6，0=星期日）。

### **58. 如何使用 `systemd-run` 创建临时定时器？**
**答案：** 通过 CLI 按需创建 systemd 临时定时器单元，无需创建持久化服务文件。

### **59. 什么是 `logrotate` 配置？**
**答案：** Linux 守护程序，根据文件大小或时间间隔轮转、压缩和清理系统日志。

### **60. 什么是 `rsync` 归档模式（`-avz`）？**
**答案：** 远程同步文件，保留权限、时间戳和符号链接（`-a`），输出详细信息（`-v`）并启用压缩（`-z`）。

---

## 🟡 **第二部分：面向云与 Kubernetes 的 Python（第 61–130 题）**

### **61. 使用 `boto3` 编写 Python 脚本，审计并删除创建超过 30 天且未挂载的 EBS 卷。**
**答案：**
```python
import boto3
from datetime import datetime, timezone, timedelta

def cleanup_unattached_ebs(days=30, dry_run=True):
    ec2 = boto3.client("ec2", region_name="us-east-1")
    cutoff = datetime.now(timezone.utc) - timedelta(days=days)
    res = ec2.describe_volumes(Filters=[{"Name": "status", "Values": ["available"]}])
    for vol in res.get("Volumes", []):
        if vol["CreateTime"] < cutoff:
            print(f"[ACTION] Volume {vol['VolumeId']} ({vol['Size']}GB) eligible.")
            if not dry_run:
                ec2.delete_volume(VolumeId=vol["VolumeId"])

if __name__ == "__main__":
    cleanup_unattached_ebs(30, dry_run=False)
```

### **62. 使用官方 `kubernetes` 客户端编写 Python 脚本，触发 Deployment 滚动重启。**
**答案：**
```python
from kubernetes import client, config
from datetime import datetime, timezone

def restart_deployment(ns: str, name: str):
    try: config.load_incluster_config()
    except config.ConfigException: config.load_kube_config()
    apps = client.AppsV1Api()
    now = datetime.now(timezone.utc).isoformat()
    body = {"spec": {"template": {"metadata": {"annotations": {"kubectl.kubernetes.io/restartedAt": now}}}}}
    apps.patch_namespaced_deployment(name=name, namespace=ns, body=body)

if __name__ == "__main__":
    restart_deployment("production", "payment-service")
```

### **63. 使用 `boto3` 编写 Python 脚本，扫描全部 S3 存储桶并启用 KMS 加密。**
**答案：**
```python
import boto3
from botocore.exceptions import ClientError

def enforce_s3_encryption():
    s3 = boto3.client("s3")
    for bucket in s3.list_buckets().get("Buckets", []):
        name = bucket["Name"]
        try:
            s3.get_bucket_encryption(Bucket=name)
        except ClientError as e:
            if e.response["Error"]["Code"] == "ServerSideEncryptionConfigurationNotFoundError":
                print(f"Enabling AES256 on {name}")
                s3.put_bucket_encryption(
                    Bucket=name,
                    ServerSideEncryptionConfiguration={
                        "Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]
                    }
                )

if __name__ == "__main__":
    enforce_s3_encryption()
```

### **64. 如何使用 Python 抓取并解析 Prometheus 指标端点？**
**答案：**
```python
import requests
from prometheus_client.parser import text_string_to_metric_families

def parse_metrics(url: str, metric_name: str):
    res = requests.get(url, timeout=5)
    for family in text_string_to_metric_families(res.text):
        if family.name == metric_name:
            for sample in family.samples:
                print(f"Name: {sample.name}, Labels: {sample.labels}, Value: {sample.value}")

if __name__ == "__main__":
    parse_metrics("http://localhost:9090/metrics", "http_requests_total")
```

### **65. 如何使用 Python 排空并替换 AWS ASG 中的工作节点？**
**答案：**
```python
import boto3, time
from kubernetes import client, config

def rolling_asg_update(asg_name: str):
    config.load_kube_config()
    core = client.CoreV1Api()
    asg = boto3.client("autoscaling")
    ec2 = boto3.client("ec2")
    instances = asg.describe_auto_scaling_groups(AutoScalingGroupNames=[asg_name])["AutoScalingGroups"][0]["Instances"]
    for inst in instances:
        iid = inst["InstanceId"]
        node_name = ec2.describe_instances(InstanceIds=[iid])["Reservations"][0]["Instances"][0]["PrivateDnsName"]
        core.patch_node(node_name, {"spec": {"unschedulable": True}})
        asg.terminate_instance_in_auto_scaling_group(InstanceId=iid, ShouldDecrementDesiredCapacity=False)
        time.sleep(60)
```

---

## 🔴 **第三部分：面向 DevOps 的 Go、高级自动化与故障操作手册（第 66–200 题）**

### **66. 为什么 Go（Golang）成为云原生和 DevOps 工具的主流语言？**
**答案：** 可编译为单个静态二进制文件，没有外部运行时依赖，启动极快，内存占用低，原生支持并发（Goroutine 和 Channel），且具备强类型安全性（Docker、Kubernetes、Terraform、Prometheus 均使用 Go 编写）。

### **67. 比较 Go 中的 Goroutine 与操作系统线程。**
**答案：** Goroutine 是由 Go 运行时调度器（m:n 调度器）管理的轻量级用户态线程。每个 Goroutine 初始仅需 **2KB 栈内存**（操作系统线程需要 1–8MB），上下文切换只需纳秒级时间。

### **68. 什么是 Go Channel？它如何协调并发任务？**
**答案：** 在 Goroutine 之间安全收发数据的有类型通道，无需显式互斥锁（“不要通过共享内存来通信，而应通过通信来共享内存”）。

### **69. 使用官方 `client-go` 库编写 Go 程序，列出命名空间中的所有 Pod。**
**答案：**
```go
package main

import (
    "context"
    "fmt"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/tools/clientcmd"
)

func main() {
    config, _ := clientcmd.BuildConfigFromFlags("", clientcmd.RecommendedHomeFile)
    clientset, _ := kubernetes.NewForConfig(config)
    pods, _ := clientset.CoreV1().Pods("production").List(context.TODO(), metav1.ListOptions{})
    for _, pod := range pods.Items {
        fmt.Printf("Pod: %s, Status: %s\n", pod.Name, pod.Status.Phase)
    }
}
```

### **70. 编写具有超时限制的 Go HTTP 健康检查探针。**
**答案：**
```go
package main

import (
    "net/http"
    "time"
)

func checkHealth(url string) bool {
    client := http.Client{Timeout: 2 * time.Second}
    resp, err := client.Get(url)
    if err != nil || resp.StatusCode != http.StatusOK {
        return false
    }
    return true
}
```

### **71. Go 中的 `sync.WaitGroup` 是什么？**
**答案：** 使用 `Add()`、`Done()` 和 `Wait()` 协调等待一组并发 Goroutine 执行结束。

### **72. Go 中的 `context.Context` 是什么？为什么云操作必须使用它？**
**答案：** 跨 API 边界传递截止时间、取消信号和请求作用域的值，确保父请求超时时终止下游网络调用。

### **73. 什么是 Go `defer` 语句？**
**答案：** 安排函数调用在所在函数返回前执行，广泛用于资源清理（`defer file.Close()`、`defer resp.Body.Close()`）。

### **74. 什么是 Go `select` 语句？**
**答案：** 允许 Goroutine 同时等待多个 Channel 通信，并执行最先就绪的分支。

### **75. 什么是 Go 互斥锁（`sync.Mutex` 与 `sync.RWMutex`）？**
**答案：**
- **`sync.Mutex`：** 独占互斥锁。
- **`sync.RWMutex`：** 允许多个并发读者或一个独占写者。

### **76. Go 自定义 Kubernetes 控制器的架构是什么？**
**答案：** 使用 `InformerFactory`、`Lister` 和 `Workqueue` 处理 Kubernetes API Server 发出的调谐事件。

### **77. 什么是 Go Cobra 框架？**
**答案：** 构建现代 CLI 工具的标准库，支持子命令、标志和自动生成帮助文档（`kubectl` 和 `hugo` 均使用它）。

### **78. 什么是 Go Viper 框架？**
**答案：** 完整的 Go 应用配置解决方案，支持 JSON、YAML、环境变量和远程键值存储。

### **79. 什么是 Go 交叉编译？**
**答案：** 在一台机器上利用环境变量为不同操作系统和架构编译二进制文件：`GOOS=linux GOARCH=arm64 go build -o app_arm64`。

### **80. 什么是 Go `cgo`？为什么容器 scratch 镜像必须使用 `CGO_ENABLED=0`？**
**答案：** `CGO_ENABLED=0` 禁止链接主机 C 库（`glibc`），生成完全静态链接的二进制文件，可在空的 Docker `FROM scratch` 容器中运行。

### **81. 什么是 Bash 数组切片（`${ARR[@]:1:2}`）？**
**答案：** 从指定偏移索引开始，提取指定长度的数组元素子集。

### **82. 什么是 Bash 关联数组（`declare -A MAP`）？**
**答案：** Bash 4+ 中的键值哈希映射：
```bash
declare -A SERVERS
SERVERS["web"]="10.0.0.1"
SERVERS["db"]="10.0.0.2"
```

### **83. 什么是 Bash 间接变量引用（`${!VAR}`）？**
**答案：** 求取名称存储在 `VAR` 中的那个变量的值。

### **84. 什么是 Bash 带超时的读取（`read -t 5`）？**
**答案：** 最多等待 5 秒用户输入，超时后返回非零状态。

### **85. 什么是 Bash 算术求值（`$(( 5 * 2 ))`）？**
**答案：** 在双圆括号中进行原生整数算术求值。

### **86. 什么是 Python `boto3` 分页器？**
**答案：** 自动遍历多页 API 响应（`paginator.paginate()`），获取数千个云对象，无需手动处理 `NextToken`。

### **87. 什么是 Python `boto3` 等待器？**
**答案：** 轮询 AWS 服务状态，直到达到指定条件（`waiter.wait(InstanceIds=['...'])`），避免自定义 while-sleep 循环。

### **88. 什么是用于 SSH 自动化的 Python `fabric`？**
**答案：** 通过 SSH 远程执行 Shell 命令并上传、下载文件的高层 Python 库。

### **89. 什么是 Python `pexpect`？**
**答案：** 通过创建子进程和匹配输出模式，自动化交互式控制台应用（输入密码或确认）。

### **90. 什么是 Python `paramiko`？**
**答案：** SSHv2 协议的底层原生 Python 实现，用于自定义 SFTP 和 SSH 客户端。

### **91. 什么是 Bash Here-String（`<<< "$STRING"`）？**
**答案：** 直接将字符串变量传给命令的标准输入，无需 `echo | cmd`。

### **92. 什么是 Bash 空命令（`:`）？**
**答案：** 返回退出码 0 的无操作内置命令，用于无限循环（`while :; do ... done`）或设置变量默认值。

### **93. 什么是 Bash 多文件输出（`tee`）？**
**答案：** 读取标准输入，同时写入标准输出和一个或多个文件。

### **94. 什么是 Bash 按分隔符拆分字符串（`IFS=',' read -ra ARR <<< "$STR"`）？**
**答案：** 使用内部字段分隔符，将带分隔符的字符串拆分为数组。

### **95. 什么是 Python `uuid.uuid4()`？**
**答案：** 生成密码学安全的随机 UUID，用于分布式关联 ID 和请求跟踪。

### **96. 什么是 Python `tempfile.NamedTemporaryFile`？**
**答案：** 创建安全的临时文件，在退出上下文管理器时自动删除。

### **97. 什么是 Python `secrets` 模块？**
**答案：** 生成密码学安全的随机数和令牌，用于密码与身份验证密钥。

### **98. 什么是 Python `hashlib.pbkdf2_hmac`？**
**答案：** 安全密钥派生函数，使用 SHA256 的 HMAC 进行数千轮迭代，用于密码哈希。

### **99. 什么是 Python `urllib3.PoolManager`？**
**答案：** `requests` 内部用于客户端连接复用的线程安全连接池管理器。

### **100. 什么是 Python `jinja2.Template`？**
**答案：** 通过变量替换、条件和循环动态渲染配置文件。

### **101. 什么是 Bash `mktemp`？**
**答案：** 在 `/tmp` 中创建具有唯一随机名称的安全临时文件或目录。

### **102. 什么是 Bash `basename` 和 `dirname`？**
**答案：**
- `basename /var/log/app.log` $\rightarrow$ `app.log`
- `dirname /var/log/app.log` $\rightarrow$ `/var/log`

### **103. 什么是 Bash `realpath`？**
**答案：** 将相对路径、符号链接和父目录引用（`..`）解析为规范化绝对路径。

### **104. 什么是 Bash `getopts`？**
**答案：** 在脚本中解析单字符命令行选项和参数的内置工具。

### **105. 什么是 Bash 子 Shell 退出码（`$?`）？**
**答案：** 保存最近执行的前台命令的退出状态。

### **106. 什么是 Python `dotenv`（`python-dotenv`）？**
**答案：** 从 `.env` 文件读取键值对并加入环境变量（`os.environ`）。

### **107. 比较 Python `attrs` 与 `pydantic`。**
**答案：** `attrs` 侧重类创建和减少样板代码；`pydantic` 侧重运行时数据解析及严格的模式校验。

### **108. 什么是 Python `marshmallow`？**
**答案：** 对象序列化和反序列化库，在复杂对象和 Python 原生数据类型之间转换。

### **109. 什么是 Python `celery`？**
**答案：** 通过 Redis 或 RabbitMQ 消息代理管理后台作业的分布式任务队列。

### **110. DevOps 工具中的 Python `fastapi` 是什么？**
**答案：** 高性能 Web 框架，用于构建微服务、Webhook 接收器和内部 DevOps API，并自动生成 OpenAPI 文档。

### **111. 什么是 Bash `shuf`？**
**答案：** 生成随机排列，或从输入文件中随机抽取行（用于随机选择金丝雀节点）。

### **112. 什么是 Bash `comm`？**
**答案：** 逐行比较两个已排序文件，输出文件 1 独有、文件 2 独有或两者共有的行。

### **113. 什么是 Bash `cut`？**
**答案：** 使用字段分隔符提取文件每行的指定部分或列（`cut -d: -f1 /etc/passwd`）。

### **114. 什么是 Bash `tr`？**
**答案：** 转换、删除或压缩标准输入中的字符（`tr '[:lower:]' '[:upper:]'`）。

### **115. 比较 Bash `sort -u` 与 `uniq`。**
**答案：** `uniq` 仅删除相邻重复行；`sort -u` 对整个文件排序，并全局删除所有重复行。

### **116. 什么是 Python `typer`？**
**答案：** 基于 Click 构建的 CLI 库，利用 Python 类型提示自动生成命令行接口。

### **117. 什么是 Python `rich`？**
**答案：** 终端格式化库，可直接在 CLI 工具中渲染丰富的彩色文本、表格、进度条和 Markdown。

### **118. 什么是 Python `watchdog`？**
**答案：** 文件系统事件监控库，在磁盘文件创建、修改或删除时触发回调。

### **119. 什么是 Python `schedule`？**
**答案：** 进程内 Python 作业调度库，用可读性强的语法运行周期性作业。

### **120. DevOps 自动化中的 Python `pytest` 是什么？**
**答案：** 测试框架，用于针对基础设施脚本、API 响应和 CLI 工具编写单元测试和集成测试。

### **121. 什么是 Bash `head -n` 和 `tail -n`？**
**答案：** 输出文件的前 $N$ 行或后 $N$ 行（`tail -f` 实时流式显示新追加的行）。

### **122. 什么是 Bash `wc -l`？**
**答案：** 统计标准输入或文件中的总行数。

### **123. 什么是 Bash `grep -E`（扩展正则表达式）？**
**答案：** 启用扩展正则表达式（`+`、`?`、`|`、`()`），无需反斜杠转义。

### **124. 什么是 Bash `grep -v`？**
**答案：** 反转匹配条件，选择不匹配的行。

### **125. 什么是 Bash `grep -o`？**
**答案：** *仅*输出匹配行中准确匹配的部分。

### **126. 什么是 Python `boto3` 客户端错误处理（`botocore.exceptions.ClientError`）？**
**答案：** 捕获 AWS API 异常，并检查 `e.response['Error']['Code']`，处理特定错误（`NoSuchBucket`、`ThrottlingException`）。

### **127. 什么是 Python `kubernetes.watch.Watch`？**
**答案：** 从 API Server 流式接收 Kubernetes 资源的实时事件更新，无需轮询。

### **128. 什么是 Python `docker` SDK？**
**答案：** 官方 Python 库，可通过 API 控制 Docker 守护进程、构建镜像、管理容器并读取日志。

### **129. 什么是 Python `gitpython`？**
**答案：** 以编程方式与 Git 仓库交互的 Python 库（克隆、检出分支、创建提交）。

### **130. 什么是 Python `pyOpenSSL`？**
**答案：** OpenSSL 的 Python 封装，用于生成密钥、创建 CSR 和检查 X.509 证书字段。

### **131. 什么是 Bash `seq`？**
**答案：** 生成数字序列（`seq 1 10`）。

### **132. 什么是 Bash `column -t`？**
**答案：** 将未对齐的表格文本格式化为整齐、间距均匀的可视列。

### **133. 什么是 Bash `fold`？**
**答案：** 按指定列宽对输入行进行换行。

### **134. 什么是 Bash `paste`？**
**答案：** 将多个文件的对应行并排合并，以制表符分隔。

### **135. 什么是 Bash `split`？**
**答案：** 按行数或字节大小将大文件拆分为小块（`split -b 100M large.tar.gz`）。

### **136. 什么是 Python `pytest-mock`？**
**答案：** 在单元测试中提供基于 fixture 的云 SDK 和外部 API 模拟的插件。

### **137. 什么是 Python `responses`？**
**答案：** 单元测试中用于模拟 Python `requests` 调用的工具库。

### **138. 什么是 Python `moto`？**
**答案：** 在本地模拟 AWS 服务的全面库，无需 AWS 账户即可测试 `boto3` 脚本。

### **139. 什么是 Python `freezegun`？**
**答案：** 在 Python 单元测试中冻结和模拟时间，以测试 TTL 和过期逻辑。

### **140. 什么是 Python `hypothesis`？**
**答案：** 基于属性的测试框架，生成多样化测试用例，发现自动化逻辑中的边界缺陷。

### **141. 什么是 Bash `tac`？**
**答案：** 逆序拼接和输出文件（最后一行最先输出）。

### **142. 什么是 Bash `nl`？**
**答案：** 输出文件时为各行编号。

### **143. 什么是 Bash `fold -s`？**
**答案：** 在空格边界换行，避免将单词拆到多行。

### **144. 什么是 Bash `rev`？**
**答案：** 逐字符反转每一行。

### **145. 什么是 Bash `expand` 和 `unexpand`？**
**答案：** 在文本文件中将制表符转换为空格，或将空格转换为制表符。

### **146. 什么是 Python `structlog`？**
**答案：** 结构化日志库，在应用调用链中绑定上下文键值对，输出结构化 JSON 日志。

### **147. 什么是 Python `loguru`？**
**答案：** 零配置 Python 日志库，支持自动堆栈格式化、文件轮转和彩色输出。

### **148. 什么是 Python `coloredlogs`？**
**答案：** 为 CLI 终端工具的 Python 标准日志输出着色。

### **149. 什么是 Python `psutil`？**
**答案：** 跨平台库，用于获取硬件利用率（CPU、内存、磁盘、网络）和正在运行的进程信息。

### **150. 什么是 Python `cryptography` 库？**
**答案：** 标准密码学原语库，提供 AES-GCM 加密、RSA/ECC 密钥生成和 X.509 解析。

### **151. 什么是 Bash `readlink -f`？**
**答案：** 递归跟随所有符号链接，将路径规范化。

### **152. 什么是 Bash `env -i`？**
**答案：** 在干净、空白且不继承任何环境变量的环境中执行命令。

### **153. 什么是 Bash `exec`？**
**答案：** 用指定命令替换当前 Shell 进程，不创建新的进程 ID。

### **154. 什么是 Bash `time` 内置命令？**
**答案：** 测量命令执行消耗的实际时间、用户态和内核态 CPU 时间。

### **155. 什么是 Bash `ulimit`？**
**答案：** 控制进程资源限制（最大打开文件数、最大栈大小、最大用户进程数）。

### **156. 什么是 Python `scapy`？**
**答案：** 强大的交互式数据包操作库，用于生成、嗅探和构造网络数据包。

### **157. 什么是 Python `netaddr`？**
**答案：** 解析、操作和计算 IP 地址、子网、CIDR 和 MAC 地址的库。

### **158. 什么是 Python `socket` 模块？**
**答案：** 直接访问 BSD Socket API 的底层网络接口。

### **159. 什么是 Python `ssl` 模块？**
**答案：** Socket 对象的 TLS/SSL 加密封装。

### **160. 什么是 Python `ipaddress` 模块？**
**答案：** 用于检查和计算 IPv4、IPv6 网络属性及子网重叠的标准库。

### **161. 比较 Bash `alias` 与函数。**
**答案：** 别名是简单的字符串替换；函数支持位置参数、局部变量和逻辑分支。

### **162. 什么是 Bash `history` 命令？**
**答案：** 按时间顺序显示已执行的 Shell 命令列表及行号。

### **163. 什么是 Bash `bind`？**
**答案：** 将 Readline 键盘快捷键绑定到 Shell 编辑功能。

### **164. 什么是 Bash `type` 命令？**
**答案：** 判断命令是 Shell 内置命令、别名、函数，还是磁盘上的外部二进制文件。

### **165. 比较 Bash `which` 与 `command -v`。**
**答案：** `command -v` 符合 POSIX 标准，作为 Shell 内置命令速度更快；`which` 是外部二进制文件，在不同操作系统上的行为可能不一致。

### **166. 什么是 Python `multiprocessing.Pool`？**
**答案：** 将 CPU 密集型任务分配到固定的工作进程池。

### **167. 什么是 Python `asyncio.Semaphore`？**
**答案：** 限制同时访问共享资源的最大并发协程数。

### **168. 什么是 Python `asyncio.Queue`？**
**答案：** 线程安全的 FIFO 队列，用于协调异步流水线中的生产者和消费者协程。

### **169. 什么是 Python `aiohttp`？**
**答案：** 面向高吞吐量 API 集成的异步 HTTP 客户端和服务端框架。

### **170. 什么是 Python `httpx`？**
**答案：** 同时支持同步、异步 API 和 HTTP/2 的现代 HTTP 客户端。

### **171. 什么是 Bash `logger` 命令？**
**答案：** 直接向 Linux 系统日志服务（`/var/log/syslog` / systemd journal）发送自定义日志消息。

### **172. 什么是 Bash `watch` 命令？**
**答案：** 按固定间隔（默认 2 秒）重复执行命令，全屏显示实时输出。

### **173. 什么是 Bash `timeout` 命令？**
**答案：** 运行命令，超过指定时长后使用 `SIGTERM`/`SIGKILL` 终止。

### **174. 什么是 Bash `yes` 命令？**
**答案：** 持续输出 `y`（或指定字符串），自动响应交互式 CLI 提示。

### **175. 什么是 Bash `nohup` 命令？**
**答案：** 使命令不受挂断信号（`SIGHUP`）影响，终端断开后进程仍可在后台继续运行。

### **176. 什么是 Python `boto3` 资源成本跟踪？**
**答案：** 通过 Python 脚本为所有动态创建的 AWS 资源添加标签（`Environment`、`CreatedBy`、`Owner`），实现 FinOps 成本归属。

### **177. Python AWS Lambda 处理函数的结构是什么？**
**答案：** `def lambda_handler(event, context):` 接收触发载荷（`event`）和运行时元数据（`context`）。

### **178. 什么是 Python AWS Step Functions 本地执行？**
**答案：** 使用 Docker 容器和 Python SDK 在本地测试无服务器状态机。

### **179. DevOps 中的 Python `sqlalchemy` 是什么？**
**答案：** 对象关系映射器（ORM）和 SQL 工具包，用于在自动化流水线中与关系型数据库交互。

### **180. 什么是 Python `alembic`？**
**答案：** 通过 Python 代码管理的轻量级 PostgreSQL/MySQL 数据库迁移工具。

### **181. 比较 Bash `chown` 与 `chmod`。**
**答案：** `chown` 修改文件的属主和属组；`chmod` 修改读、写、执行权限。

### **182. 什么是 Bash `umask`？**
**答案：** 设置新建文件和目录的默认权限掩码（例如 `022` 对应目录权限 `755`、文件权限 `644`）。

### **183. 什么是 Bash 粘滞位（`chmod +t`）？**
**答案：** 应用于目录（例如 `/tmp`），使其中的文件只能由其所有者或 root 删除或重命名。

### **184. 什么是 Bash SUID 位（`chmod u+s`）？**
**答案：** 以文件所有者的权限执行二进制程序，而非运行用户的权限（例如 `/usr/bin/passwd`）。

### **185. 什么是 Bash SGID 位（`chmod g+s`）？**
**答案：** 使目录内新建文件继承目录的属组，而非用户的主组。

### **186. 什么是 Python `click.group`？**
**答案：** 为复杂 CLI 工具创建嵌套的多层命令体系（`cli deploy backend`）。

### **187. 什么是 Python `click.prompt`？**
**答案：** 交互式提示用户输入，支持密码隐藏选项（`hide_input=True`）。

### **188. 什么是 Python `click.progressbar`？**
**答案：** 在终端工具中为长时间运行的迭代任务渲染可视进度条。

### **189. 什么是 Python `pyinstrument`？**
**答案：** 统计式 Python 代码分析器，输出分层调用树以定位执行瓶颈。

### **190. 什么是 Python `line_profiler`？**
**答案：** 逐行 CPU 分析工具，分析函数内每条语句消耗的执行时间。

### **191. 比较 Bash `crontab -e` 与 `/etc/cron.d/`。**
**答案：** `crontab -e` 编辑特定用户的 cron 表；`/etc/cron.d/` 存放系统范围的模块化 cron 作业文件，其中显式指定用户名字段。

### **192. 什么是 Bash `at` 命令？**
**答案：** 安排命令在未来的指定时间执行一次（`at 2:00 AM tomorrow`）。

### **193. 什么是 Bash `systemctl list-timers`？**
**答案：** 列出所有活动的 systemd 定时器单元、下次触发时间和上次执行时间。

### **194. 什么是 Bash `journalctl -u`？**
**答案：** 过滤并显示特定服务单元的 systemd 日志（`journalctl -u nginx.service -f`）。

### **195. 什么是 Bash `dmesg -T`？**
**答案：** 输出带有人类可读时间戳的 Linux 内核环形缓冲区消息。

### **196. 什么是 Python `pytest-cov`？**
**答案：** 测量测试套件代码覆盖率百分比的 Pytest 插件。

### **197. 什么是 Python `black`？**
**答案：** 风格严格统一的 Python 代码格式化工具，确保团队之间代码库风格一致。

### **198. 什么是 Python `ruff`？**
**答案：** 用 Rust 编写的极速 Python 检查和格式化工具，可替代 flake8、isort 和 black。

### **199. 什么是 Python `mypy`？**
**答案：** 分析类型提示的 Python 静态类型检查器，用于预防运行时 `TypeError` 缺陷。

### **200. 什么是企业自动化操作手册标准？**
**答案：**
1. **幂等性：** 重复运行产生相同状态，不发生错误。
2. **试运行模式（`--dry-run`）：** 修改前预览操作。
3. **结构化日志：** 输出机器可读的 JSON 日志。
4. **信号处理：** 在 `SIGINT`/`SIGTERM` 时清理临时资源。
5. **审计与遥测：** 记录执行人、使用的参数和执行时长。
