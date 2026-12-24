# Hetu PoCI 项目跨设备接续文档（HANDOFF）

> **交接日期**：2026-12-25  
> **目标受众**：新设备上的 Claude（作为主架构师 / 方案把关人 / 文档整合人）  
> **协作模式**：你负责**架构把关、数据审核、协议/白皮书整合**；重度 H100 实验与底层跑数由本机 Codex 执行并交付精简数据表。

---

## 1. 给新设备 Claude 的开场白（直接复制即可接管）

> 请阅读 `projects/hetu-poci/HANDOVER.md`，以及 `projects/hetu-poci/docs/` 下的三份核心文档和 `projects/hetu-poci/benchmarks/` 下的 H100 实测结果。熟悉全部上下文后，用简短几句话确认你已掌握我们的架构定位、已达标数据、以及下一步要让 Codex 跑的 4 项 Bench 任务即可，先不要急着改方案或写长文。

---

## 2. 项目背景与老板红线（必须严格遵守）

### 核心目标
设计一套新的 AI 推理挖矿公链协议 **Hetu PoCI（Proof of Causal Inference，因果推理工作量证明）**，在兼容主流大模型（DeepSeek / Qwen / Llama）FP8 推理与无订单冷启动的前提下，**正面解决 Pearl 的核心痛点 P01（纯矩阵空挖与真实 AI 推理无法区分、导致收益倒挂）**，形成可独立支撑技术白皮书的协议级原创方案。

### 四方精准定位（不要混淆！）
1. **Pearl（基准对手）**：低秩加噪单矩阵 PoW + 彩票；无法区分随机空挖和真实推理（P01）；INT7 覆盖 Down 层时输出严重漂移（29,573/32,768 token 偏移）。
2. **Youlong（外部学者 Youlong Ding 论文 `arxiv:2610.25347`）**：将 Pearl `fp8-scheme` 的 4 项经验门槛统一为一个敏感性条件。**老板已明确否决将 Youlong 方案作为 Hetu 白皮书核心**（属于 Pearl 微调）。本方案**不依赖 Youlong**。
3. **同事团队 3.1（论文 03/04/05）**：做了 **论文 03（FP8 自适应精确内积）**、**论文 04（能效前沿与 60%/89% 覆盖调度）**、**论文 05（W7A7 Down 整数域精确恢复，0 偏移）**。属于极有价值的**算子与工程底座**，但底层仍沿用 Pearl 矩阵乘路径、未解决 P01。
4. **Hetu PoCI（本方案原创协议层）**：复用成熟矩阵 PoW 原语（如同区块链复用椭圆曲线/PoW），吸收同事论文 04/05 的算子成果，**原创核心建立在「单链双凭证 + 异步 32 层轨迹承诺 + 延迟信标 ECVRF 随机单切片 Groth16 ZK + L1 自适应硬件容差 + 质押罚没与双轨奖励」**。

### 五条绝对防跑偏红线（前任 Codex 踩过的坑，严禁再犯）
- ❌ **不是两条链**：全程只有**一条链、一个区块头**，区块头带必选 `BasePoWTicket`（Tier 1 基础保底奖）和可选 32 字节 `TrajectoryRoot`（Tier 2 高额推理加成奖）。
- ❌ **严禁再做全 32 层全量 ZK 证明**：实测外推需 ~108 单卡年，已证伪放弃；改用**平时 0 ZK（仅轻量哈希承诺）+ 中奖后异步单切片 ZK**。
- ❌ **严禁在全 32 层推理主路径跑五路精确 FP8**：实测比原生 FP8 慢 **+767.85%**（加 PoW 达 **+1015.27%**），已证伪放弃；主路径必须走**单路原生 FP8（或单路 W7A7+R37）**，论文 03 仅用于单切片 ZK 的参考内积语义。
- ❌ **严禁死磕“与 H100 未公开分组舍入逐位一致”**：业务端允许合理 FP8 误差，单切片 ZK 使用 **Higham L1 自适应硬件容差** $|C - \text{ExactDot}| \le \gamma \sum |a_k b_k| + \delta$（原生 H100 100% 通过）。
- ❌ **严禁为了迎合证明难度而放弃主流大模型**（严禁再提随机小模型分类等偏离产品目标的方案）。

---

## 3. 已定型文档索引

所有设计文档已整理完毕，位于本目录 `docs/` 下（同时已提交至 `hetu-pouw` 仓库的 `feat/hetu-poci-spec` 分支）：
1. [docs/executive-brief.md](docs/executive-brief.md) — 给老板与管理层的决策简报（定位、实测总账、诚实边界、6 周测试网排期）。
2. [docs/whitepaper-core.md](docs/whitepaper-core.md) — 正式技术白皮书核心章节草案（系统/威胁模型、单链双凭证四阶段状态机、L1 自适应容差数学定义、双轨博弈证明、H100 评测）。
3. [docs/implementation-spec.md](docs/implementation-spec.md) — 工程级详细技术实现规范（Wire Format、双 CUDA Stream 异步采集伪代码、4 通道联合单切片 Groth16 电路、链上 `PendingAudit` / `Slashing` 状态机、以及**第 7 节交由 Codex 执行的 4 项剩余 Benchmark 清单**）。

---

## 4. 已完成的全部 H100 实测硬数据（Llama 3.1 8B / 32 层 / H100 80GB）

原始摘要文件已同步附在 `benchmarks/` 目录下：

| 模块 | 核心实测结果 | 证据文件 | 状态 |
| :--- | :--- | :--- | :--- |
| **常态 32 层异步轨迹承诺** | 耗时 **+1.080%**（4490 → 4539 ms/批）、显存 **+0.603 MiB**、能耗 **+1.270%**、非中奖 0 写盘 0 建树、模拟中奖 CPU 建树 399 ms、首词 160/160 零差异 | [benchmarks/A.md](benchmarks/A.md) | ✅ 已达标 |
| **L1 自适应容差（防随机伪造）** | $\gamma = 0.0031173$；原生 H100 真实输出通过率 **100%**（16,777,216/16,777,216）；单值随机误通过率从 98.69% 降至 **9.44%**；**4 通道联合误通过率 0.00894%**（375/4,194,304） | [benchmarks/B.md](benchmarks/B.md), [benchmarks/l1_result.json](benchmarks/l1_result.json) | ✅ 已达标 |
| **完整单切片 Groth16 ZK** | 覆盖权重 Merkle + Gate SiLU × Up + 14,336 维 L1 容差点积 + 残差 + 4,096 维下一层 RMSNorm；约束 **637,274**；核心出证 **1.069 秒**（GPU Prover 293 ms，含冷启动 2.318 s）；证明 **196 B**；独立验签 **2.279 ms**（含 ECVRF）；篡改 6/6 拒收 | [benchmarks/l1_run.log](benchmarks/l1_run.log), [benchmarks/l1_verify.log](benchmarks/l1_verify.log) | ✅ 已达标 |
| **双轨质押罚没博弈** | $E = (1-p)R - pS < 0 \implies S/R > (1-p)/p$；32 层抽 2 切片（$c=2$）防 1/32 造假需 **16× 质押**，防 10% 需 **5× 质押**；$k=2, M=10$；Decode 与 Prefill 复用同构电路 | [benchmarks/03.md](benchmarks/03.md) | ✅ 已闭环 |
| **五路精确 FP8 止损实测** | 原生 FP8 8.373 s vs 五路 72.664 s（+767.85%）vs 五路+PoW 93.380 s（+1015.27%），业务首词 512/512 一致但性能不可行 | [benchmarks/01.md](benchmarks/01.md) | ✅ 已定论 |

---

## 5. 当前接续点与下一步任务

用户接下来的推进方式是：**继续由 Codex 跑剩余的 4 项精准 Benchmark（详见 [docs/implementation-spec.md](docs/implementation-spec.md) 第 7 节）**，由你（Claude）负责审核 Codex 交回来的数值、堵漏洞、并最终定稿白皮书与工程方案：

1. **Bench-1**：单路原生 FP8（或单路 W7A7+R37）Matrix-PoW + 异步轨迹承诺合龙实测（目标总耗时增量 ≤ 15%，显存增量 ≤ 200 MiB）。
2. **Bench-2**：升级单切片电路至 **4 通道联合 + 深度 20 全模型权重树 + 常驻 GPU Prover 服务**（目标热态 P95 ≤ 2.0 s，验签 ≤ 5 ms，4 通道误通过率 < 0.01%）。
3. **Bench-3**：`BasePoWMatrixRoot` 与 `Poseidon2AuditRoot` 同源绑定约束（测试“PoW 用随机矩阵、轨迹用真实推理”的拼凑攻击 100% 拒收）。
4. **Bench-4**：双节点本地隔离测试网状态机闭环（验证 Tier 1 出块、Tier 2 交证领奖、造假超时自动 Slashing）。

---

## 6. 用户沟通偏好
- 默认中文，精炼直击重点，不写空洞的套话和长篇大论的“可行性反思”。
- 严格区分**实测数据、仿真/核算、论文结论与推断**，交代清口径和分母。
- 公开/团队仓库的 git commit 信息**不要加 AI / Claude 署名**。
