# 任务 3：Ghost File 机理、双 Benchmark 分化与 CRIU 失效场景调研

> **目的**：围绕 **Ghost File 的成因与规模、在真实 Agent 负载中的发生频率与双 Benchmark 分化、Crab 源码级放大机制与调参边界、以及 CRIU 其他不可 dump 场景** 四个核心问题，给出严谨、客观、严格区分“已实测数据”与“静态风险上界”的调研分析。

---

## 一、Ghost File 的底层机理是什么？什么具体的 Agent 行为决定它的大小？

在 Linux 中，只要一个文件被 `unlink`/`rm` 删除或被包管理器原子覆盖替换，但仍有存活进程持有其打开的文件描述符（`fd`）或内存映射（`mmap`），内核就会保留该 inode 直到最后一个引用关闭。在 `/proc/<pid>/fd` 或 `/proc/<pid>/maps` 中，这类文件会带有 `(deleted)` 标记，CRIU 将其称为 **Ghost File**。

**关键机理**：CRIU 在 dump 时必须把 Ghost File 的内容完整拷贝进 checkpoint 镜像，因此 **Ghost File 的大小严格等于该被删文件原本在磁盘上的完整逻辑大小（`st_size`）**，与进程实际读取了多少页无关。

| 规模量级 | 典型 Agent 行为 | 产生 Ghost File 的直接原因 | 代表文件 / 本实验实测 |
|---|---|---|---|
| **小 (< 1 MB)**<br/>不触发默认报错 | 纯文本代码编辑、修改小配置文件、短命纯读脚本 | 文件本身很小，或命令执行完进程立刻退出释放 inode，不会留存到 Turn 边界 | 编辑器 `.swp`、短命 `pytest` 临时文件 |
| **中 (1 – 100 MB)**<br/>撞破 CRIU 默认 `1 MiB` 上限 | 1. **包管理器升级系统库**：`apt-get install/upgrade`、`pip install -U`、`conda`<br/>2. **轻量数据库临时表**：SQLite 排序/索引查询<br/>3. **重新编译覆盖运行中程序**：`make install` | 升级 `.so` 采用“写新文件 + `rename` 原子覆盖”，常驻 `bash`/`tmux`/`python` 仍 `mmap` 旧库；SQLite 对临时表习惯 `open()` 后立即 `unlink()` | **本实验实测**：<br/>• `libc.so.6`：`1.159 – 1.285 MiB`<br/>• `libstdc++.so.6.0.30`：`1.052 MiB`<br/>• SQLite `/var/tmp/etilqs_*`：`1.217 MiB` |
| **大 (100 MB – 数十 GB)**<br/>严重放大拷贝开销 | 1. **升级大型 ML/科学计算库**（`libtorch`/`libcuda`/`libmkl`）<br/>2. **Python / ML 临时对象**：`tempfile.TemporaryFile()`、`/dev/shm` 缓存<br/>3. **清理正在写入的日志**：`rm server.log` 但后台服务未重启 | `TemporaryFile()` 在 Linux 下创建后默认立刻 `unlink`；后台服务持续持有被删日志的 `fd` 并不断追加写入 | 随原文件大小或日志写入量持续膨胀 |

---

## 二、Ghost File 在真实 Agent 负载中多不多？双 Benchmark 分化如何？

为避免以偏概全，下文严格区分 **“67 条真实运行实测”** 与 **“445 条命令级潜在风险暴露上界”** 两类证据，并对比 Crab 论文使用的两个 Benchmark（Terminal-Bench 2.0 与 SWE-bench Verified）。

### 2.1 已有真实运行实测：67 条 Terminal-Bench 轨迹按官方类别统计

直接读取 `~/workspace/terminal-bench/original-tasks/<task>/task.yaml` 的官方 `category` 字段，对全部 67 条有效运行轨迹（覆盖 45 个独立任务）分组统计：

| 官方任务类别 (`category`) | 轨迹数 | 独立任务数 | 总轮次 | Full 评估次数 | `failed:full` 次数 | **实测触发 `>1 MiB` Ghost File 轨迹数（占比）** | 最终恢复失败数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`system-administration`** | 1 | 1 | 8 | 6 | **5 (83.3%)** | **1 / 1 (100.0%)** | **1** |
| **`data-science`** | 5 | 3 | 65 | 33 | **24 (72.7%)** | **3 / 5 (60.0%)** | 0 *(靠重放过关)* |
| **`model-training`** | 2 | 2 | 14 | 11 | **5 (45.5%)** | **1 / 2 (50.0%)** | 0 *(靠重放过关)* |
| **`file-operations`** | 5 | 3 | 37 | 14 | 1 (7.1%) | **1 / 5 (20.0%)** | 0 |
| **`software-engineering`** | 23 | 15 | 257 | 58 | **27 (46.6%)** | **2 / 23 (8.7%)** | **2** |
| `debugging` | 5 | 3 | 38 | 9 | 2 (22.2%) | 0 *(文件锁)* | 0 |
| `optimization` | 2 | 1 | 9 | 6 | 2 (33.3%) | 0 *(校验异常)* | 0 |
| `security` / `mathematics` / `scientific-computing` / `machine-learning` / `data-processing` / `data-querying` / `games` / `personal-assistant` / `video-processing` | 24 | 17 | 182 | 34 | **0 (0.0%)** | **0 / 24 (0.0%)** | 0 |
| **合计** | **67** | **45** | **610** | **171** | **66 (38.6%)** | **8 / 67 (11.9%)** | **3** |

**67 条实测中的真实规模与典型案例**：
- **实测规模**：触发报错的 8 条轨迹（3 条失败 + 5 条靠重放通过），精确大小全部落在 **`1.052 – 1.285 MiB`**（刚超出默认 `1.000 MiB` 上限）。
- **典型非 `apt` 案例（1 条）**：`query-optimize`（`data-science`）任务是优化 Open English Wordnet SQLite 数据库的慢 SQL 查询，全程未升级 `libc6`，但 SQLite 执行大表查询排序时自动在 `/var/tmp/etilqs_*` 创建了 **`1.217 MiB` 的 unlinked 临时表**并触发 CRIU 报错——证明即使基础镜像最新，数据库类 Agent 照样会触发 Ghost File。
- **另外 7 条 `apt`/依赖升级案例**：`sqlite-with-gcov`、`build-pov-ray`、`build-pmars`（3 条最终失败）、`rstan-to-pystan` ×2、`pytorch-model-cli`、`gcode-to-text`（升级 `libc.so.6` 或 `libstdc++.so.6.0.30`）。

### 2.2 潜在风险暴露上界：Terminal-Bench 2.0 全量 445 条轨迹（89 任务）按类别扫描

> **严谨口径声明**：本节统计的是 Agent 轨迹中**实际执行过的 shell 命令（仅提取 `bash_command` 的 `keystrokes`）**，反映的是 **“高危动态操作暴露率（潜在风险上界）”**；执行相关命令**并不必然**在 Turn 边界产生 Ghost File，也**无法得出真实字节大小**。

| 官方任务类别 (`category`) | 轨迹数 | 独立任务数 | 执行 `apt install/upgrade` | 执行 `pip/uv/conda` | 执行 `make/gcc/cmake` | 执行 `sqlite/db` | **强诱发操作 (`apt` 或 `db`)** | **任意高危操作（去重）** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`system-administration`** | 45 | 9 | **37 (82%)** | 1 (2%) | 11 (24%) | 5 (11%) | **37 (82.2%)** | **37 (82.2%)** |
| **`model-training`** | 20 | 4 | **10 (50%)** | **15 (75%)** | 9 (45%) | 0 (0%) | **10 (50.0%)** | **15 (75.0%)** |
| **`data-science`** | 40 | 8 | **12 (30%)** | **20 (50%)** | 4 (10%) | **5 (12%)** | **17 (42.5%)** | **30 (75.0%)** |
| **`debugging`** | 25 | 5 | 5 (20%) | 5 (20%) | 5 (20%) | **5 (20%)** | **10 (40.0%)** | **20 (80.0%)** |
| **`scientific-computing`** | 40 | 8 | **15 (38%)** | **18 (45%)** | 2 (5%) | 0 (0%) | **15 (37.5%)** | **28 (70.0%)** |
| **`software-engineering`** | 125 | 25 | **31 (25%)** | 24 (19%) | **50 (40%)** | 0 (0%) | **31 (24.8%)** | **73 (58.4%)** |
| **`file-operations`** | 25 | 5 | 7 (28%) | 9 (36%) | 2 (8%) | **5 (20%)** | **12 (48.0%)** | **14 (56.0%)** |
| **`machine-learning`** | 15 | 3 | 5 (33%) | 0 (0%) | 7 (47%) | 0 (0%) | 5 (33.3%) | 7 (46.7%) |
| `games` / `video-processing` / `data-querying` / `unknown` | 20 | 4 | 6 (30%) | 15 (75%) | 2 (10%) | 0 (0%) | 6 (30.0%) | 16 (80.0%) |
| `mathematics` / `data-processing` | 40 | 8 | 8 (20%) | 8 (20%) | 5 (12%) | 0 (0%) | 8 (20.0%) | 11 (27.5%) |
| `security` | 40 | 8 | 5 (12%) | 2 (5%) | 0 (0%) | 0 (0%) | 5 (12.5%) | **7 (17.5%)** |
| `personal-assistant` / `optimization` | 10 | 2 | 0 (0%) | 0 (0%) | 0 (0%) | 0 (0%) | **0 (0.0%)** | **0 (0.0%)** |
| **Terminal-Bench 2.0 全量合计** | **445** | **89** | **141 (31.7%)** | **117 (26.3%)** | **97 (21.8%)** | **20 (4.5%)** | **156 (35.1%)** | **258 (58.0%)** |

*(补充：静态扫描 Terminal-Bench 全部 241 个原始任务的 `solution.sh` 也呈相同趋势——`apt` 22.4%、编译 21.6%、`pip` 19.5%、数据库 2.9%，去重 43.2%；另含 14 个 PyTorch/GPU 任务和 7 个 QEMU 任务。)*

### 2.3 双 Benchmark 横向对比（Terminal-Bench 2.0 vs. SWE-bench Verified）与原论文评估盲区

| 对比维度 | SWE-bench Verified（论文 Benchmark 2） | Terminal-Bench 2.0（论文 Benchmark 1） |
|---|---|---|
| **任务类别构成** | **单一类别**：100% 为 12 个 Python 开源仓库（Django/SymPy/Scikit-learn/Astropy 等）的 Bug 修复 | **16 个跨领域类别**：系统运维、C/C++ 编译构建、数据科学、ML 训练、科学计算、数据库、安全等 |
| **容器环境特征** | **完全静态预装**：每个 Issue 对应固定版本 Python + conda 镜像，无需动态装包 | **高度动态演进**：基础镜像精简，Agent 需自主执行 `apt`/`pip`/编译源码/启动数据库与服务 |
| **典型 Agent 行为** | `grep` → 编辑 `.py` 文件 → 短命 `pytest`（无常驻后台进程、无 `.so` 替换） | 交互式 `tmux` 长驻 shell + `apt`/`pip` 升级 `.so` + 长时编译 + SQLite/gRPC 服务 |
| **Full Ckpt 占比** | **极低（论文 Fig. 13 显示 ≈ 0%）**，绝大多数为 `Skip` 与 `FS-only` | **显著更高**（67 条非初始轮次 Full 占 **19.15%**，`sysadmin`/`data-sci`/`model-train` 更高） |
| **Ghost File 风险** | **几乎为 0%** | **高频暴露**：445 条全量中 35.1% 执行 `apt/db`，67 条实测中 **11.9% (8/67)** 直接超 1 MiB 报错 |

- **关于原论文是否 cherry-pick 的客观判断**：与其说是作者刻意 cherry-pick，不如说是 **SWE-bench 的纯静态代码修改结构（几乎不调 CRIU）+ Terminal-Bench 早期基础镜像尚未触发 `libc6` 升级** 共同掩盖了该问题。
- **当前数据缺口与下一步实测补齐方案**：目前我们仅在 67 条轨迹上拿到 `>1 MiB` 的实测报错（CRIU 对 `<1 MiB` 静默拷贝不报错）。后续换到新服务器后，可通过**宿主机 `/proc/<pid>/{fd,maps}` `(deleted)` 旁路探针**（零 CRIU 开销），在 Terminal-Bench（分层抽 25–30 任务）与 SWE-bench（抽 20–30 任务）上直接采出完整的真实 Ghost File 频率、精确字节大小 CDF 分布以及持有进程归因。

---

## 三、从 Crab 源码看：CRIU 失败为何拖垮系统？提高 `ghost-limit` 能否解决？

### 3.1 Crab 真实源码的放大机制（与论文乐观描述的差异）

论文 §5.3 将 CRIU 视为黑盒，描述事务性生命周期在单次失败时仅放弃当前轮次、不影响历史快照。但直接审计 Crab 真实源码后发现，**持续性 CRIU 失败会被放大成全盘锁死**：

1. **连带丢弃已成功的 ZFS 快照**（[crab/workers/composite.py L301–L350](file:///users/IcyLI/workspace/crab-reproduction/crab/workers/composite.py#L301-L350)）：
   - 当 `process_step`（CRIU）失败时，`L344` 直接调用 `self._runtime.discard_partial_checkpoint(...)`，将同一轮次已经执行成功的 ZFS 文件系统快照一并作废。
2. **失败不重置 `soft-dirty`，导致后续所有轮次永久锁死**（[crab/system.py L998–L1012](file:///users/IcyLI/workspace/crab-reproduction/crab/system.py#L998-L1012)）：
   - 只有在 `result.status.value == "succeeded"` 时，Crab 才会调用 `self.inspector.mark_checkpoint_complete(...)` 清零进程 `soft-dirty` 脏页标记。
   - 因此一旦常驻进程持有超限 Ghost File 导致 CRIU 失败一次，**`process_dirty` 将永久保持 `True`**——后续哪怕 Agent 只修改了文件、根本没动进程，调度器仍会在每一轮强行发起 `Full` Checkpoint → 再次撞 CRIU 失败 → 再次丢弃成功的 ZFS 快照，**彻底击穿语义过滤机制，造成无界状态陈旧**（而非“仅丢失当前 1 轮进度”）。
3. **补充澄清（`agent-in-a-sandbox` 模式下的 CRIU 范围）**：
   - [crab/sandbox.py L255–L609](file:///users/IcyLI/workspace/crab-reproduction/crab/sandbox.py#L255-L609) 的 `ignore_process_rules` 仅将 Agent 进程排除在 **Host Inspector 监控** 之外，**并未将其排除在 CRIU 转储之外**（`runc checkpoint` 按整个容器 cgroup 转储）；源码实际是在 [crab/runtime/runc.py L166–L186, L2281–L2299](file:///users/IcyLI/workspace/crab-reproduction/crab/runtime/runc.py#L2281-L2299) 中默认硬开启了 `--tcp-established` 与 `--tcp-skip-in-flight` 来硬扛活跃 TCP 连接。

### 3.2 客观判断：到底能不能靠提高 `ghost-limit` 解决？

结论需要**分层实事求是地看**：

- **对当前实测的 `1–2 MiB` 常规报错：确实能快速工程止血**
  - 实验 1 单变量消融已证明，不改 Crab 源码，仅将 `ghost-limit` 从 `1 MiB` 调至 `64 MiB`（并开启 `file-locks`），3 个构建失败案例 **3/3 全部恢复通过**，67 条有效恢复率从 `95.52% → 100%`。
- **但从系统架构与规模化角度，提高限制不能一劳永逸，存在 3 个根本局限**：
  1. **每轮 1:1 重复写放大与静态阈值两难**：CRIU 对 Ghost File 无增量去重，只要持有进程不退出，后续每一轮 Full Checkpoint 都会重复全量拷贝（破坏 ZFS CoW 增量优势）；静态上限设小了挡不住大型 ML 库/临时表/日志，设大了则存在高并发长轨迹下打爆存储与冻结延迟的风险。
  2. **没有解决“无状态壳进程误触发”的语义冗余**：多数报错只是因为常驻 `bash`/`tmux` 映射了旧 `libc.so.6`，这些无状态交互壳进程本身并没有需要 CRIU 保存的内存状态。
  3. **完全解决不了 Ghost File 之外的其他 CRIU 失效**：一旦触发文件锁、`/proc` 竞态、GPU/CUDA 或活跃外部连接等失败，上述 `system.py:998` + `composite.py:344` 的**死锁放大链依然会被原样引爆**。

---

## 四、除了 Ghost File，Crab / CRIU 还有哪些做不到的真实场景？

结合 67 条实测日志与真实 Agent 生产负载，按 **“底层原因 + 出现频率 + 是否值得研究”** 系统盘点如下：

| 失效场景 | 为什么 CRIU / Crab 做不到（底层机理） | 在真实 Agent 中是否频繁？ | 是否值得重点考虑？ |
|---|---|---|---|
| **1. 文件锁（`flock`/`fcntl`）** | 锁归属内核 inode/文件表，CRIU 默认拒绝 dump 以防恢复后锁语义冲突（需显式 `--file-locks`） | **较常见**（67 条实测撞了 2 条：`merge-diff-arc-agi-task`；Git/包管理/DB 常用） | **不值得单独做研究**（属工程配置项），但佐证 CRIU 默认配置脆弱 |
| **2. `/proc` 短命子进程竞态** | CRIU 遍历 `/proc` 收集进程树时，并发子进程恰好退出/回收导致收集失败 | **偶发**（67 条实测撞了 1 条：`kv-store-grpc`） | **不值得单独做**，靠 `cgroup freeze` 或重试可规避 |
| **3. GPU / CUDA 上下文** | CRIU 只理解 CPU 内存与 POSIX 内核对象，完全看不到 GPU 显存（VRAM）、CUDA 驱动与计算队列 | **ML/AI Agent 中极高频**（Terminal-Bench 全量 241 任务已有 14 个 torch/GPU 相关任务） | **⭐ 值得关注**（顶会热点，如 `CRIUgpu`/`cuda-checkpoint`，但依赖 GPU 硬件资源） |
| **4. 活跃外部 TCP / TLS 长连接** | 外部连接绑定对端状态、序列号与加密会话；即使硬开 `--tcp-established`，恢复后对端早已超时 RST 或重发导致外部副作用重复 | **联网 / API / 数据库 / 多 Agent 中极高频** | **⭐ 极其值得**（单机 C/R 跨向真实联网 Agent 的核心边界） |
| **5. 无状态壳进程假脏页 & 非阻塞终端失步** | Inspector 只看 `soft-dirty` 不懂进程语义；异步后台命令（`tmux`）跨 Turn 运行时与 Turn 边界快照天然失步 | **交互式终端 Agent 中极高频** | **⭐ 值得关注**（Agent 场景独有的语义空白） |
| **6. 嵌套虚拟化（QEMU/KVM）与 FUSE** | `/dev/kvm` 的 vCPU/设备状态与用户态文件系统挂载点不受标准 CRIU 支持 | **偏小众**（全量 241 任务中 QEMU 占 7 个，约 2.9%） | **不值得单独攻克 CRIU**，切 MicroVM 或任务级重试更合理 |
