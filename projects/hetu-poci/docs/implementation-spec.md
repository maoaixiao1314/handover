# Hetu PoCI 详细技术实现规范（v1.0）

> **文档定位**：面向研发落地与剩余 Benchmark 验证的工程级技术实现文档  
> **配套文档**：[决策简报](executive-brief.md) · [白皮书核心章节](whitepaper-core.md)  
> **日期**：2026-12-24

---

## 1. 总体系统架构与模块划分

Hetu PoCI 运行在**单一公链**之上，矿工端由三个松耦合进程协作完成，全节点端仅需纯 CPU 验签模块：

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                          Hetu 矿工节点（GPU 机器）                          │
│                                                                           │
│  ┌───────────────────────────────────────┐   ┌─────────────────────────┐  │
│  │ 1. 推理与挖矿引擎（vLLM / SGLang 扩展）  │   │ 2. 常驻 GPU Prover 服务  │  │
│  │  • 主流模型单路原生 FP8 / W7A7+R37 执行  │   │  • 启动时常驻 R1CS + PK  │  │
│  │  • 单路矩阵 PoW 彩票检查（绑定父块哈希）  │   │    （PinToGPU 消除冷启动） │  │
│  │  • Compute Stream：主推理零阻塞         │   │  • 收到 N+k 信标后异步出证 │  │
│  │  • Commit Stream：轻量哈希 + 异步 D2H   │   │  • 输出 196B Groth16 证明 │  │
│  └───────────────┬───────────────────────┘   └────────────┬────────────┘  │
│                  │ 仅 918KB/批 异步写入                      │ 仅中奖时读取    │
│                  ▼                                        │               │
│       ┌──────────────────────────────────────────┐        │               │
│       │  主机 Pinned RAM 环形缓冲（4 槽 × 918KB）  │────────┘               │
│       │  • 99.99% 未中奖批次直接覆盖（0 写盘）       │                        │
│       │  • 中奖批次异步落盘 + 构造 Poseidon2 树     │                        │
│       └──────────────────────────────────────────┘                        │
└────────────────────────────────────┬──────────────────────────────────────┘
                                     │ P2P 广播区块 N / 交易 SubmitAuditProof
                                     ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                         Hetu 全节点（纯 CPU，无须 GPU）                      │
│  • 区块 N：验证 BasePoWTicket（毫秒级）→ 发放 R_base，登记 PendingAudit[N]    │
│  • 区块 N+k：冻结随机信标 BeaconSeed[N] = BlockHash[N+k]                    │
│  • 区块 N+k+1..N+k+M：验签 ECVRF + 196B Groth16（~2.3ms）→ 释放 R_bonus     │
│  • 区块 N+k+M+1：超时未通过 → 自动执行 Slashing 没收质押金 S                  │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 核心数据结构与密码学承诺格式

### 2.1 链上模型注册表（`ModelRegistryEntry`）
所有可参与 Tier 2 奖励的主流开源大模型须通过创世配置或链上治理预先注册：

```go
type ModelRegistryEntry struct {
    ModelID          uint32   // 全局唯一模型编号（如 1 = Llama-3.1-8B-Instruct-FP8）
    NumLayers        uint16   // Transformer 层数 L（如 32）
    HiddenDim        uint32   // 隐藏层维度 d_model（如 4096）
    IntermediateDim  uint32   // FFN 中间维度 d_ff（如 14336）
    WeightMerkleRoot [32]byte // 全模型权重行 Poseidon2 Merkle 根（树深约 19~20）
    GammaNum         [32]byte // L1 自适应容差分子（大整数，BN254 标量编码）
    GammaDen         [32]byte // L1 自适应容差分母
    DeltaBF16        uint64   // BF16 最小尾数半步长定点数
    Active           bool     // 是否启用 Tier 2 资格
}
```

### 2.2 区块头扩展字段（单链双凭证）
纯空挖矿工（Tier 1）将 `TrajectoryRoot` 置全零即可合法出块；真实推理矿工（Tier 2）填入非零 `TrajectoryRoot` 与质押账户：

```go
type BlockHeaderPoCI struct {
    PrevBlockHash  [32]byte
    Height         uint64
    Timestamp      uint64
    TxRoot         [32]byte

    // 第一重凭证：基础出块工作量（必选）
    BasePoWTicket  MatrixPoWTicket // 绑定 PrevBlockHash 的单路矩阵 PoW 中奖凭证

    // 第二重凭证：真实推理轨迹承诺（可选，全零表示 Tier 1 纯空挖）
    ModelID        uint32
    StageTag       uint8           // 0 = Prefill, 1 = Decode
    DecodeStep     uint32          // Prefill 固定为 0；Decode 为当前生成步号 t
    TrajectoryRoot [32]byte        // 32 字节因果轨迹承诺根
    ProverAddress  [20]byte        // 绑定链上已质押 S >= S_min 的矿工账户
}
```

### 2.3 两级轨迹承诺绑定规则（兼顾常态极速与中奖不可篡改）
- **常态（未中奖批次，占 99.99%）**：
  - GPU 在推理过程中仅用 BLAKE3 聚合各层边界摘要，不构造 Poseidon2 树，不写盘（实测耗时 +1.08%，显存 +0.60 MiB）。
- **中奖瞬间（每块仅触发 1 次）**：
  - 矿工从 Pinned RAM 中锁定该中奖批次的 32 层候选见证，在 CPU 后台线程（或 GPU 侧）构造 **Poseidon2 轨迹树**（32 叶，实测 CPU 耗时 399 ms，多核/GPU 可压至 <100 ms），得到 `Poseidon2AuditRoot`（32 B）；
  - 计算最终上链的 `TrajectoryRoot`：
    $$\text{TrajectoryRoot} = \text{Poseidon2}\big(\text{Poseidon2AuditRoot} \,\|\, \text{BasePoWMatrixRoot} \,\|\, \text{ModelID} \,\|\, \text{StageTag} \,\|\, \text{DecodeStep}\big)$$
  - **关键安全保证**：`TrajectoryRoot` 必须在区块 $N$ 打包广播时即固定上链，早于区块 $N+k$ 的信标揭晓，彻底杜绝事后研磨（Grinding）与换题攻击；同时把 `BasePoWMatrixRoot` 显式绑入其中，确保 PoW 矩阵与轨迹审计切片来自同一份张量。

---

## 3. 推理引擎侧实现：单路原生 FP8 + 异步承诺流水线

### 3.1 算子主路径规范
- **严禁全 32 层跑五路精确 FP8**：已实测全量五路耗时 +767.85%（[01.md](../../work/hetu-poci-test/01.md)）。
- **生产主路径**：
  - **FP8 路线**：H100 原生单路 FP8 Tensor Core 执行 `Gate` / `Up` / `Down` 投影 + 单路矩阵 PoW 彩票检查（复用同事论文 04 的 60%/89% 分档路由策略，按能效最优动态覆盖）；
  - **W7A7 兼容路线**：直接复用同事论文 05（R37）的单路 W7A7 + 整数域精确恢复内核（实测 89.2% 覆盖仅 +12.13% 耗时、0 token 偏移）。

### 3.2 零阻塞双 CUDA Stream 异步采集流水线
为了确保轨迹承诺对推理主路径延迟影响 ≤ 2%，采集逻辑必须严格隔离到独立 CUDA Stream：

```python
# 伪代码：推理引擎单层 Hook 的异步采集与环形缓冲协议
# compute_stream: 推理引擎主计算流
# commit_stream:  独立低优先级非阻塞流 (torch.cuda.Stream(priority=0))
# ring_buf:       4 槽主机锁页内存 (torch.empty((4, 918208), dtype=torch.uint8, pin_memory=True))

def on_layer_post_mlp(layer_idx, slot_id, gate_in, up_out, down_in, down_out, resid_out, next_rms_in):
    # 1. 在 compute_stream 上记录极轻量事件（无 CPU 同步）
    ev = layer_events[layer_idx]
    ev.record(compute_stream)

    # 2. commit_stream 等待本层计算完成，绝不阻塞下一层 compute_stream
    with torch.cuda.stream(commit_stream):
        commit_stream.wait_event(ev)

        # 2a. GPU 原地提取本层候选位置（如固定/哈希选定位置）的紧凑切片（单层仅 ~28.7 KB）
        slice_pkt = pack_layer_candidate_gpu(
            layer_idx, gate_in, up_out, down_in, down_out, resid_out, next_rms_in
        )

        # 2b. GPU 轻量 BLAKE3 累加本层边界摘要（显存增量 < 1 MiB）
        gpu_blake3_update(slot_id, layer_idx, slice_pkt)

        # 2c. 异步 D2H 拷贝至主机 Pinned RAM 对应槽位（non_blocking=True）
        ring_buf[slot_id, layer_idx].copy_(slice_pkt, non_blocking=True)
```

- **批次结束处理**：
  - 若本批未命中 PoW 目标（99.99%）：仅递增 `slot_id = (slot_id + 1) % 4`，**零落盘、零 CPU 建树**。
  - 若本批命中 PoW 目标：调用 `commit_stream.synchronize()`，将 `ring_buf[slot_id]` 拷贝到独立持久化槽位，立即构造 32 叶 `Poseidon2AuditRoot` 并随区块 $N$ 广播，随后将见证异步转存至本地 NVMe 供 $N+k$ 区块出证使用。

---

## 4. 延迟信标 ECVRF 抽检协议

为防矿工操控抽检位置，协议采用标准 **ECVRF-EDWARDS25519-SHA512-ELL2**（或 BN254 友好 VRF），参数初值 $k = 2$、$M = 10$：

1. **信标触发**：当链高度到达 $H = N + k$ 时，区块 $N$ 的挑战种子自动确定：
   $$\alpha_N = \text{SHA256}\big(\text{"HETU\_POCI\_VRF\_V1"} \,\|\, \text{ChainID} \,\|\, \text{BlockHash}_{N+k} \,\|\, \text{BlockHash}_N \,\|\, \text{TrajectoryRoot}_N\big)$$
2. **坐标派生**：矿工用其注册的 VRF 私钥对 $\alpha_N$ 生成 `(vrf_beta, vrf_proof)`，由 `vrf_beta` 确定性派生 $c$ 个不重复切片（生产推荐 $c = 2$，每个切片含 $m = 4$ 个输出通道）：
   - 层号：$l_i \in \{0, \dots, L-1\}$（无放回抽样）
   - 批内样本与位置：$(b_i, t_i)$
   - 输出通道集合：$\mathcal{J}_i = \{j_{i,0}, j_{i,1}, j_{i,2}, j_{i,3}\} \subset \{0, \dots, d_{\text{model}}-1\}$（无放回抽样 4 通道）
3. **验证方式**：ECVRF 证明在全节点 CPU 上校验（< 0.2 ms），确认 `(l_i, b_i, t_i, J_i)` 与区块 $N$ 及 $N+k$ 绑定无误后，再将坐标作为公开输入送入 Groth16 验签器。

---

## 5. 升级版单切片 Groth16 电路规范（4 通道联合 + 全模型树）

在已完成实测的单通道电路（[ab/main.go](../../work/hetu-poci-test/ab/main.go)，637,274 约束，1.069 秒出证）基础上，生产电路升级为 **4 通道联合单切片电路**（将随机误通过率从 9.44% 压低至 **0.00894%**，且 4 个通道共享同一份 14,336 维输入激活与同一份 4,096 维下一层均方计算）：

### 5.1 公开输入（Public Inputs）
1. `ModelWeightRoot`（BN254 Fr）：链上注册的全模型权重根
2. `TrajectoryRoot`（BN254 Fr）：区块 $N$ 提交的轨迹根
3. `SliceCoordHash`（BN254 Fr）：由 ECVRF 派生的 `(Stage, Step, Layer l, Batch b, Token t, J[0..3])` 摘要
4. `GammaNum`, `GammaDen`, `DeltaBF16`：链上冻结的 L1 容差参数

### 5.2 电路五大约束块
1. **轨迹与 PoW 矩阵绑定约束**：
   - 验证当前私有切片摘要经深度 5 的 Poseidon2 Merkle 路径还原为 `Poseidon2AuditRoot`，并结合 `BasePoWMatrixRoot` 还原为公开输入 `TrajectoryRoot`。
2. **全模型权重归属约束**：
   - 对 4 个被抽中通道 $j \in \mathcal{J}$ 的权重行 $w_j \in \text{E4M3FN}^{14336}$，分别计算行承诺 `Poseidon2(w_j, scale_w_j)`，并验证其深度 ~20 的 Merkle Inclusion Proof 均归属于 `ModelWeightRoot`。
3. **非线性激活衔接约束（Gate SiLU × Up → Down 输入）**：
   - 对采样通道验证 E4M3FN 解码 → 查表 `SiLU(gate)` → 乘 `up` → 规范量化为 FP8，强制等于 `down_in` 的对应输入项。
4. **4 通道联合 L1 自适应硬件容差约束（无域回绕整数化实现）**：
   - 将 E4M3FN 有限码字按 $2^9 = 512$ 精确映射为有符号整数 $\hat{a}_k, \hat{b}_{j,k}$；
   - 对每个 $j \in \{0,1,2,3\}$，在 BN254 标量域内并行累加（14,336 项乘积和绝对值上限远低于 $2^{50} \ll r_{\text{BN254}}$，无模回绕风险）：
     $$D_j = \sum_{k=1}^{14336} \hat{a}_k \hat{b}_{j,k}, \qquad L_{1,j} = \sum_{k=1}^{14336} |\hat{a}_k \hat{b}_{j,k}|$$
   - 为避免电路内浮点除法，采用**交叉整数乘法**验证容差不等式（带范围位宽约束防止负数溢出）：
     $$\text{GammaDen} \cdot \left| \text{Scaled}(C_{\text{claimed}, j}) - D_j \right| \le \text{GammaNum} \cdot L_{1,j} + \text{GammaDen} \cdot \text{Scaled}(\delta)$$
5. **残差与下一层 RMSNorm 衔接约束**：
   - 验证 `resid_out[j] = BF16Add(resid_in[j], C_claimed[j])`；
   - 验证 4,096 维 `resid_out` 的均方根倒数 `inv_rms` 满足平方区间约束，并验证下一层输入 `next_rms_in[j] = RMSNorm(resid_out[j], inv_rms, rms_weight[j])` 与下一层承诺一致。

### 5.3 常驻 GPU Prover 服务化（消除冷启动）
实测 [run.log](../../work/hetu-poci-test/ab/l1/run.log) 显示：单次证明总耗时 2.318 秒中，超过 1.25 秒浪费在进程启动、加载 R1CS 与把 Proving Key 拷贝到 GPU 上，实际 **Solver（389 ms）+ ICICLE GPU Prover（293 ms）合计仅 0.68 秒**。
- 生产环境将 Prover 封装为常驻 gRPC/Unix-Socket 守护进程，启动时一次性执行 `PinToGPU`，预留 ~1.5 GB 显存或运行在辅助 GPU / 空闲时间片上，即可将热态端到端出证稳定压在 **1.0–1.5 秒** 以内。

---

## 6. 链上共识与质押罚没状态机

### 6.1 链上核心状态表
```go
type PendingAudit struct {
    BlockHeight    uint64
    BlockHash      [32]byte
    ProverAddress  [20]byte
    ModelID        uint32
    TrajectoryRoot [32]byte
    BeaconHeight   uint64   // N + k (k = 2)
    DeadlineHeight uint64   // N + k + M (M = 10)
    BonusAmount    uint64   // 待解锁的 R_bonus
    LockedStake    uint64   // 本次审计占用的可罚没质押额度 S
    Status         uint8    // 0=Pending, 1=Verified, 2=Slashed
}
```

### 6.2 区块生命周期执行逻辑
1. **区块 $N$ 入块（`OnBlockCommit`）**：
   - 必须通过 `VerifyMatrixPoW(Header.BasePoWTicket, Header.PrevBlockHash, DifficultyTarget)`，否则拒块。
   - 立即向 `Coinbase` 发放基础出块奖励 `R_base`（例如占总区块发行量的 25%）。
   - 若 `Header.TrajectoryRoot != ZeroHash`：
     - 检查 `ProverStake[ProverAddress].Available >= S_min`（$c=2$ 时推荐 $S_{\min} = 16 \times R_{\text{bonus}}$）；
     - 将 `S_min` 从 `Available` 划入 `Locked`，写入 `PendingAudits[N]`；若质押不足则区块非法。
2. **区块 $N+k$ 入块（`OnBeaconReady`）**：
   - 冻结 `BeaconHash[N] = BlockHash[N+k]`，矿工监听到此事件后立即触发本地常驻 Prover 出证并广播 `SubmitAuditProofTx`。
3. **审计证明交易（`HandleSubmitAuditProofTx`）**：
   - 检查 `BeaconHeight < CurrentHeight <= DeadlineHeight` 且状态为 `Pending`；
   - 校验 ECVRF 证明并派生 $c$ 个切片坐标；
   - 调用 BN254 Groth16 验签器校验 196 字节证明（~2.3 ms/份）；
   - 全部通过 → 状态置 `Verified`，释放 `LockedStake` 回 `Available`，铸造并支付 `R_bonus`（占总区块发行量的 75%）。
4. **超时清算（`EndBlock`）**：
   - 扫描 `DeadlineHeight == CurrentHeight` 且仍为 `Pending` 的记录；
   - 状态置 `Slashed`，**没收 `LockedStake`（销毁或转入国库/验证者奖励池）**，取消 `R_bonus`。

---

## 7. 交由 Codex 执行的剩余 Benchmark 清单

前期已完成 32 层异步承诺（+1.08%）、L1 自适应容差统计（$\gamma=0.003117$）和单通道 Groth16（1.069s）验证。在正式进入主网开发前，剩余 **4 项精准 Benchmark** 交由 Codex 逐项补齐：

| 编号 | Benchmark 任务 | 核心测试内容 | 硬性验收门槛 |
| :--- | :--- | :--- | :--- |
| **Bench-1** | **单路原生 FP8 Matrix-PoW + 异步轨迹承诺合龙实测** | 在 Llama 3.1 8B / DeepSeek-7B 上，将单路原生 FP8（或单路 W7A7+R37）矩阵 PoW 与 `ab/a.py` 的异步 32B 轨迹承诺合入同一次推理，同机配对测端到端耗时、NVML 能耗与 GSM8K / 四选一准确率 | 相对普通原生推理总耗时增量 **≤ 15%**，显存增量 **≤ 200 MiB**，业务准确率无显著退化 |
| **Bench-2** | **4 通道联合单切片 + 全模型权重树 + 常驻 Prover 实测** | 将 `ab/main.go` 升级为 4 通道联合 L1 容差 + 深度 20 全模型权重树，并以常驻进程模式连续跑 20 次热态出证 | 热态 P95 出证耗时 **≤ 2.0 秒**，独立验签 **≤ 5 毫秒**，证明仍为 **196 B**，4 通道随机误通过率 **< 0.01%** |
| **Bench-3** | **PoW 矩阵根与轨迹审计根同源绑定验证** | 在单切片电路中补齐 `BasePoWMatrixRoot` 与 `Poseidon2AuditRoot` 的一致性约束，构造“PoW 用随机矩阵、轨迹用真实推理”的拼凑攻击用例 | 诚实样本 100% 通过，拼凑攻击样本 100% 拒收 |
| **Bench-4** | **双节点本地隔离测试网状态机闭环** | 在本地启动 2 个隔离节点（$k=2, M=10$），依次模拟：① Tier 1 纯空挖出块拿 $R_{\text{base}}$；② Tier 2 诚实推理并在窗口内交证拿 $R_{\text{base}} + R_{\text{bonus}}$；③ 恶意矿工提交假 `TrajectoryRoot` 超时/验签失败触发自动 `Slashing` | 3 类场景在双节点间达成共识一致，状态根完全对齐，无分叉/死锁 |
