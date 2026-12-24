# Crab 复现深挖、系统瓶颈定量分析与端到端 Agent 容错选题提案

> **汇报主线**：以 **“实证发现 → 因果验证 → 普适性与定量瓶颈分析 → 端到端全景抽象 → 候选选题提案”** 为逻辑主线，系统汇报本阶段围绕 Crab 复现所开展的深度机制剖析、定量微基准实验与文献调研，并提出下一阶段的研究切入点。

---

## 本阶段核心工作与关键结论总览

| 阶段 | 我做了什么 | 核心结论与分析 |
|---|---|---|
| **1. 深度归因与因果闭环** | 逐行审计 3 条构建失败轨迹的原始 `DEBUG` 日志与源码；设计单变量反事实消融实验 | 钉死“**Ghost File 触发 CRIU 失败 → 事务全盘丢弃 ZFS 快照 → 无界陈旧回退 → 重放失步**”四层因果链；单变量干预使恢复率从 **`95.52% → 100%`**，恢复延迟减半 |
| **2. 普适性与瓶颈定量分析** | 按官方类别统计 67 条动态轨迹 + 静态扫描 **Terminal-Bench 全量 241 个任务**；自建 `0–500 MB` CRIU 性能微基准；调研顶会文献 | ① **43.2%（104/241）** 终端任务处于高风险动态区，跨任务类别呈现极端分化；② 500 MB Ghost File 导致 **176× 镜像膨胀**与 **5× 冻结延迟**，证明简单调参不可行；③ 明确 CRIU 脆弱性的多维边界与三层递进解法 |
| **3. 端到端全景与选题提案** | 跳出 Crab 单一故障假设，构建 Step-by-Step 端到端 Agent 故障风险图与覆盖矩阵 | 明确切分 **A（C/R 已覆盖）/ B（C/R 存在盲区）/ C（C/R 无效，需新机制）** 三类容错边界，凝练 **3 个候选研究方向** |
| **4. 基础设施核查** | 对共享节点 `/dev/sdb` 执行只读 SMART 底层指标核查 | 确认存在 **698 个待映射坏扇区**与 **1,799 次不可纠正读错误**（非单纯老盘），制定不动 Docker 的隔离存储方案 |

---

## 一、深度故障归因与因果验证：从现象到铁证

在 67 条有效复现轨迹中，3 个 C/C++ 构建任务（`sqlite-with-gcov`、`build-pov-ray`、`build-pmars`）在注入故障后 100% 稳定复现失败。为确保归因达到**可经受审稿人检验的严谨度**，本阶段对原始 `DEBUG` 日志、Crab 源码及反事实实验进行了完整核验。

### 1. 四层故障演化链（严格区分直接日志铁证与机制推断）

```mermaid
flowchart LR
    L1["环 1：环境动态变更<br/>apt-get 升级 libc6<br/>常驻进程映射 deleted libc.so.6<br/>(1.206–1.285 MiB > 1 MiB)"]
    --> L2["环 2：事务级联放大<br/>CRIU 抛异常<br/>composite.py:304 连带丢弃<br/>已成功的 ZFS 快照"]
    --> L3["环 3：无界陈旧回退<br/>后续所有 Ckpt 失败<br/>故障后被迫回退到<br/>Turn 1–3 极旧快照"]
    --> L4["环 4：长跨度重放失步<br/>游标跳过 action=1 /<br/>非阻塞 tmux 盲发竞态<br/>→ 构建产物缺失"]
```

- **环 1（100% 直接日志证据）**：三份 `fault.log`（`build-pov-ray` L163–169、`sqlite-with-gcov` L164–170、`build-pmars` L144–150）均直接记录 CRIU 报错 `Can't dump ghost file /usr/lib/x86_64-linux-gnu/libc.so.6 of 1347584 / 1264640 size, increase limit`。
- **环 2（100% 源码 + 日志证据）**：`crab/workers/composite.py:304` 采用全有或全无事务模型；日志中同一轮次清晰呈现 `status=failed` 与 `Filesystem checkpoint worker finished ... executed=True` 并存，说明 **ZFS 快照明明成功却被连带丢弃**。
- **环 3（100% 源码 + 日志证据）**：`benchmarks/scenarios/fault.py:527-540` 注释了等待最新 Ckpt 就绪的校验，2/3 进度强行注入故障，迫使沙箱回退至 Turn 1–3（`build-pmars` L790 回退至 Turn 1，0 条命令已执行）。
- **环 4（分层证据）**：
  - `build-pmars`（**100% 直接日志 + 交叉反证**）：`terminus.py:2739-2743` 过滤条件跳过 `action_index=1` 的 `apt-get`（L818）；交叉铁证在于重放后 L851 的 Checkpoint **反常成功且不再报 `libc.so.6` 错**，确证恢复后未执行装包。
  - `sqlite-with-gcov` / `build-pov-ray`（**源码机制 + 时间戳印证**）：`terminus.py:332-420` 使用 `block=False` 非阻塞 `tmux send-keys`；`sqlite` 故障前编译耗时 **155 s**，恢复后连续盲发 10 条命令仅 **91 s** 即宣告完成（L517–518），`build-pov-ray` 需盲发 37 条命令，最终均缺失编译产物。

### 2. 单变量反事实消融验证（因果闭环）

保持 Crab 源码、测试集与故障注入点完全不变，**仅通过 `$HOME/.criu/default.conf` 将 CRIU `ghost-limit` 放宽至 `64 MiB` 并启用 `file-locks`**：

| 任务 | 默认 CRIU (`1 MiB`) | 消融 CRIU (`64 MiB + file-locks`) | 保留 Ckpt 数 | 恢复延迟 (`recovery_ms`) | 总耗时 |
|---|---|---|---|---|---|
| `sqlite-with-gcov` | `failed` | **`passed`** | `2 → 5` | `1203.5 → 603.8 ms` | 6m25s → 4m41s |
| `build-pov-ray` | `failed` | **`passed`** | `2 → 17` | `1809.8 → 804.3 ms` | 13m51s → 12m27s |
| `build-pmars` | `failed` | **`passed`** | `2 → 6` | `1404.1 → 803.5 ms` | 4m39s → 3m32s |

> **核心分析**：单变量切断环 2 后，环 3/环 4 随之消失，**3/3 全部通过**，67 条有效轨迹恢复率由 **`95.52% → 100%`**，证明上述故障链具有严格因果关系。

---

## 二、系统级普适性与瓶颈定量分析：从个案到规律

为判断上述现象究竟是“偶发配置问题”还是“Agent 沙箱 C/R 的深层系统瓶颈”，本阶段从 **负载普适性、定量性能微基准、多维失效边界与文献定位** 四个维度展开了系统分析。

### 发现 1：CRIU 失效并非偶发，跨 Agent 任务类别呈现极端分化

1. **动态实测（67 条有效轨迹，45 个独立任务）**：
   - 共 **13 / 67 条轨迹（19.4%，近 1/5）** 触发 `failed:full`（累计 66 次），其中 **8 条（11.9%）** 为 Ghost File 超限（引发 61/66 = **92.4%** 的失败次数），其余 5 条为 `--file-locks`（2 条）、`/proc` 竞态（1 条）与框架校验异常（2 条）。
   - 按 `task.yaml` 官方 `category` 分组，呈现显著两极分化：

| 官方任务类别 | 轨迹数 | Full 评估次数 | `failed:full` 次数 | Ghost File 触发率 | 最终失败 |
|---|---:|---:|---:|---:|---:|
| **`system-administration`** | 1 | 6 | 5 (83.3%) | **100.0%** (1/1) | **1** |
| **`data-science`** | 5 | 33 | 24 (72.7%) | **60.0%** (3/5) | 0 |
| **`model-training`** | 2 | 11 | 5 (45.5%) | **50.0%** (1/2) | 0 |
| **`file-operations`** | 5 | 14 | 1 (7.1%) | **20.0%** (1/5) | 0 |
| **`software-engineering`** | 23 | 58 | 27 (46.6%) | **8.7%** (2/23) | **2** |
| `debugging` / `optimization` | 7 | 15 | 4 (26.7%) | 0% *(锁/校验)* | 0 |
| `security` / `math` / `sci-comp` / `ml` 等 9 类 | 24 | 34 | **0 (0.0%)** | **0.0%** (0/24) | 0 |

2. **静态外推（Terminal-Bench 全量 241 个任务 `solution.sh` 扫描）**：
   - `apt-get install/upgrade`：**54 / 241（22.4%）**；`make/cmake/gcc/cargo`：**52 / 241（21.6%）**；`pip/uv/conda install`：**47 / 241（19.5%）**；数据库操作：**7 / 241（2.9%）**。
   - 去重后 **104 / 241（43.2%）** 的真实终端任务包含高风险动态操作（此外全量中还有 **14 个** PyTorch/GPU 任务和 **7 个** QEMU 任务）。

3. **实测中全部 10 个触发 `failed:full` 的真实任务画像**：

| 失效模式 | 代表任务（类别） | 任务核心工作负载 | 触发机理与规模 | 结果 |
|---|---|---|---|---|
| **包升级 Ghost File** | `sqlite-with-gcov` / `build-pov-ray` / `build-pmars` | C/C++ 源码编译安装 | `apt` 升级 `libc.so.6` (`1.21–1.29 MiB`) + 长跨度重放失步 | ❌ 3/3 失败 |
| **包升级 Ghost File** | `rstan-to-pystan` ×2 / `pytorch-model-cli` / `gcode-to-text` | PyStan 采样 / MNIST CLI / G-code 解析 | 装依赖升级 `libc.so.6` / `libstdc++` (`1.05–1.29 MiB`) | ✅ 靠重放通过 |
| **数据库临时表 Ghost File** | `query-optimize` (`data-science`) | 优化 WordNet SQLite 慢查询 | **非 `apt`！** SQLite 自动创建 unlinked 临时表 `/var/tmp/etilqs_*` (`1.22 MiB`) | ✅ 靠重放通过 |
| **文件锁 / 竞态 / 框架** | `merge-diff-arc-agi-task` ×2 / `kv-store-grpc` / `portfolio-optimization` | Git bundle 合并 / gRPC KV 服务 / C 扩展加速 | `--file-locks` 缺失、`/proc` 短命子进程退出竞态、`validation_error` | ✅ 靠重放通过 |

> **深度分析（为什么原论文未暴露此问题）**：  
> 决定 Ghost File 大小的是被删除/覆盖原始文件的完整逻辑大小（`st_size`）。纯代码修改类负载（如论文主力评估的 **SWE-agent @ SWE-bench**，论文 Fig. 13 显示其 Full Ckpt ≈ 0%）几乎不触碰 CRIU；叠加早期基础镜像尚未触发 `libc6` 升级，导致问题被评估负载结构掩盖。而 `query-optimize`（SQLite 临时表）与全量 43.2% 的高危任务分布表明，**只要 Agent 进入真实运维、编译、数据库或 ML 场景，该问题必然大面积暴露**。

---

### 发现 2：定量微基准证明“调大 `ghost-limit` 治标不治本”

在真实数据科学/ML/服务运维场景中，升级 `libtorch`/`libcuda`、使用 Python `tempfile.TemporaryFile()` / `/dev/shm` 缓存、或删除后台服务持续写入的日志，都会产生 **100 MB – 数十 GB** 的 Ghost File。为量化单纯放宽上限的代价，我们在本地 `runc` 容器（`python:3.11-slim`，`ghost-limit 1 GB`）上实测了 **`0–500 MB`** Ghost File 对 CRIU 性能的影响：

| Ghost File 大小 (MB) | Dump 冻结耗时 (ms) | Restore 耗时 (ms) | CRIU 镜像体积 (MB) | 相对稳态 0 MB 放大 |
|---:|---:|---:|---:|---|
| **0** *(稳态)* | 218.4 | 138.9 | 2.86 | 1.0× |
| **10** | 255.0 | 159.2 | 13.86 | 镜像 4.8× |
| **50** | 251.3 | 225.6 | 53.86 | 镜像 18.8× |
| **200** | **501.3** *(2.3×)* | **436.4** *(3.1×)* | **203.86** | **镜像 71×** |
| **500** | **1,083.3** *(5.0×)* | **860.3** *(6.2×)* | **503.86** | **镜像 176×** |

> **核心分析**：CRIU 对 Ghost File 采用 **1:1 无去重全量拷贝**。只要持有进程不退出，**后续每一轮 Full Checkpoint 都会重复写盘一遍**，彻底破坏 ZFS CoW 的增量优势。在 Crab 目标的 **64–96 并发**下，哪怕仅 1/4 沙箱持有 200 MB Ghost File，单轮并发写盘就会产生 **3–5 GB** 同步 I/O 尖峰，直接击穿宿主机存储带宽。

---

### 发现 3：CRIU 脆弱性的多维边界与学术定位

结合本实验实测与生产级 Agent 负载，Ghost File 仅是容器级 C/R 脆弱性的冰山一角：

| 不可 Dump / 失效维度 | 底层机理 | 真实 Agent 出现频率 | 科研价值判断 |
|---|---|---|---|
| **Ghost File 超限 / 膨胀** | 1:1 拷贝 unlinked inode | 高频（11.9% 实测；43.2% 潜在高危） | 不宜单独立项，但为最佳 **Motivating Case** |
| **GPU / CUDA 上下文** | CRIU 仅感知 CPU/POSIX，无 VRAM 与驱动状态 | ML/AI Agent 极高频（全量 TB 已有 14 个） | ⭐ 高（`CRIUgpu` / `cuda-checkpoint` 热点） |
| **活跃外部 TCP/TLS 连接** | 绑定对端序列号与加密会话，恢复后对端已断/副作用重复 | 联网/API/DB/多 Agent 极高频 | ⭐ 极高（单机 C/R 的根本外边界） |
| **无状态壳进程 + 非阻塞终端** | CRIU 无进程语义；异步后台命令跨 Turn 失步 | 交互式 `tmux` Agent 极高频 | ⭐ 高（Agent 场景独有语义空白） |
| **文件锁 / `/proc` 竞态 / QEMU** | 未传 `--file-locks`；扫描竞态；`/dev/kvm` 不支持 | 锁较常见（2/67），QEMU 偏小众（7/241） | 工程配置或切 VM 可解，共同佐证 CRIU 脆弱性 |

**文献定位与三层技术解法空间**：
- **学术界现状**：SOSP / OSDI / ATC / EuroSys 中**没有论文单独研究 CRIU Ghost File**（单点问题过窄，易被质疑可通过 `--link-remap` 或切换 MicroVM 规避）。顶会关注的是更高维度的系统矛盾（如 VAS-CRIU、FastFreeze、CRIUgpu、Crab）。
- **核心系统矛盾抽象**：Ghost File 精准撕开了 **“动态 Agent 环境（频繁装包/编译/临时表/异步进程）”与“CRIU 静态脆弱性 + 全有或全无事务模型”** 之间的根本冲突。
- **三层递进解法**：
  1. **工程止血层**：启用 CRIU `--link-remap`，将同分区 unlinked inode 重新硬链接回 ZFS 根文件系统以复用 ZFS CoW（*局限：对 `/dev/shm` `tmpfs`、跨挂载点及 GPU/TCP 无效*）。
  2. **系统创新层（容错可降级 + 进程语义感知）**：打破 `composite.py` 全盘丢弃事务，CRIU 失败时**优雅降级保留 ZFS 快照**；引入**进程语义分类**，对无状态 `bash`/`tmux` 壳进程采用轻量重建（Respawn），彻底绕开旧 `libc.so.6` 映射。
  3. **混合架构层**：按负载特征动态路由 C/R 后端（容器 ZFS/CRIU ↔ MicroVM ↔ FS 快照 + 幂等重放），并结合非 C/R 容错机制补齐端到端闭环。

---

## 三、端到端 Agent 容错全景分析与候选选题提案

跳出 Crab 论文“人为删除沙箱模拟崩溃”的单一设定，本阶段从独立研究者视角梳理了端到端 Agent 任务的完整生命周期，明确划分了 **现有 C/R 已覆盖、现有 C/R 做不好、以及 C/R 本身无效** 的三类边界。

### 1. 端到端全链路故障风险全景图

```mermaid
flowchart TD
    S1["Step 1: 环境构建 Setup<br/>docker build / rootfs / ZFS"] --> S2["Step 2: 初始化 Bootstrap<br/>加载 Prompt / Proxy / C0"]
    S2 --> S3a["Step 3a: LLM 推理 Think"]
    S3a --> S3b["Step 3b: Coordinator + Inspector<br/>eBPF+soft-dirty / 异步 C/R"]
    S3b --> S3c["Step 3c: 沙箱执行 Act<br/>文件/装包/编译/后台服务/tmux"]
    S3c --> S3d["Step 3d: 外部交互 External<br/>API / 远程 DB / Git / 多 Agent"]
    S3d --> S3e["Step 3e: 观测返回 Observe"]
    S3e -- "下一轮 Turn" --> S3a
    S3e -- "完成" --> S4["Step 4: 验收 Verification"] --> S5["Step 5: 清理 Teardown"]

    F3["🔴 F3: CRIU 自身 dump 失败<br/>Ghost File/锁/竞态/GPU → 无界陈旧 (Gap 1)"] -.-> S3b
    F4["✅ F4: Turn 边界宿主机宕机/抢占<br/>(Crab 核心强项)"] -.-> S3b
    F5["🔴 F5: Intra-Turn 长命令中途崩溃<br/>20min 编译第18min崩 (Gap 2)"] -.-> S3c
    F6["🔴 F6: OOM / 死锁 / 盘满<br/>原样恢复仍原地再崩 (C/R 无效, Gap 3)"] -.-> S3c
    F7["✅ F7: 本地误删/写坏环境<br/>(Proactive Rollback 有效)"] -.-> S3c
    F9["🔴 F9: 外部副作用无法回滚 & 多 Agent 级联<br/>活跃 TLS 断连 (C/R 无效, Gap 4)"] -.-> S3d
    F8["🔴 F8: 非阻塞 tmux 跨轮失步 (Gap 5)"] -.-> S3e
```

### 2. 三类故障的容错边界结论
- **A 类（现有 C/R 已解决得好）**：Turn 边界瞬态宿主机宕机/Spot 抢占、Agent 误删本地文件后的主动回滚。
- **B 类（需要 C/R，但现有方案存在核心空白）**：CRIU 脆弱性与事务性无界陈旧（Gap 1）、Intra-Turn 长命令中途崩溃（Gap 2）、无状态壳进程假脏页、非阻塞终端跨轮失步（Gap 5）。
- **C 类（Checkpoint 本身无效，必须设计新容错机制）**：
  - **非瞬态资源/逻辑崩溃（OOM/死锁/盘满，Gap 3）**：原样恢复只会原地再次崩溃，必须引入“故障归因 + 弹性扩容/迁移 + 上下文诊断反馈”；
  - **外部副作用与多 Agent 协同（Gap 4）**：本地快照无法撤销远程 API/DB 写入或已发往其他 Agent 的消息，必须依赖代理层语义幂等、延迟提交或 Saga 补偿事务。

### 3. 候选科研方向提案（待组会讨论拍板）

| 候选方向 | 聚焦痛点 | 核心设计思路 | 已有基础与定位评估 |
|---|---|---|---|
| **方向 1：容错可降级的混合 Agent C/R**<br/>*(最稳、启动最快)* | Gap 1（CRIU ~20% 失败 + 无界陈旧 + 大 Ghost File I/O 爆炸） | 打破全盘丢弃实现 ZFS 优雅降级 + 进程语义过滤与壳进程轻量重建 + `--link-remap`/MicroVM 动态路由 | **筹码最足**：已有 67 条日志、241 任务扫描、消融闭环与 0–500 MB 微基准，可直接进入原型验证 |
| **方向 2：故障归因驱动的弹性恢复 + Intra-Turn C/R** | Gap 2 + Gap 3（长命令中途崩 + OOM 原地再崩） | eBPF 监测长命令内部安全点做 Intra-Turn 快照；崩溃时内核级故障归因，区分瞬态宕机（原样恢复）与 OOM/死锁（弹性扩容或注入反馈） | **系统深度强**：直击长程编译与 ML 训练 Agent 的高频真实痛点，可与方向 1 融合 |
| **方向 3：外部副作用与多 Agent 协同的事务性容错层** | Gap 4（沙箱可回滚、外部世界与下游 Agent 不可回滚） | 宿主代理层语义事务（延迟提交/幂等去重/Saga 补偿）+ 多 Agent 分布式一致快照与局部恢复 | **格局最大、差异化极强**：彻底跳出单机快照速度内卷，切入多 Agent 生产级容错 |

---

## 附录：基础设施核查记录（`/dev/sdb` 磁盘健康实测）

为评估扩展本地实验存储的可行性，本阶段对共享节点 `/dev/sdb`（1 TB Seagate HDD，未挂载）执行了纯只读检测（`lsblk -f /dev/sdb`、`sudo smartctl -H -A /dev/sdb`）：

| SMART ID | 指标名 | VALUE / WORST / THRESH | 原始值 (`RAW_VALUE`) | 状态解读 |
|---:|---|---:|---:|---|
| **197** | `Current_Pending_Sector` | 096 / 082 / 000 | **698** | ⚠️ 高危：698 个扇区读取失败待重映射（健康盘应为 0） |
| **187** | `Reported_Uncorrect` | **001 / 001** / 000 | **1,799** | ⚠️ 高危：归一化健康值已跌至最低分 001 |
| **5** | `Reallocated_Sector_Ct` | 100 / 100 / 010 | **32** | ⚠️ 异常：已出现 32 个物理坏扇区 |
| **1** | `Raw_Read_Error_Rate` | 072 / **042** / 044 | `148,192,630` | ⚠️ 历史上曾跌破阈值（`In_the_past`） |
| **9** | `Power_On_Hours` | 077 / 011 / 000 | `20,545 h` (~2.3 年) | 正常范围（非风险主因） |

- **结论与方案**：实测确认风险源于真实物理坏道而非通电时长，当前节点 `/dev/sdb` 不宜存放重要实验数据与日志；若切换至健康新节点且同组确认无人占用，可仅将 Crab 的 rootfs 缓存与 ZFS backing file 迁至 `/mnt/sdb`，**完全不动共享 `/var/lib/docker`**。
