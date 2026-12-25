# Atoshi V2（10 万亿新币重启、合约安全加固与公链共识/跨链重构）交接文档

> **最后更新**：2026-12-26  
> **用途**：供另一台设备上的 Claude / Codex 完整接手上下文并进行**代码交叉验证（Cross-Verification）**。  
> **安全红线**：本文档仅包含公开链上地址、架构设计与代码状态，**严禁写入任何私钥、助记词、服务器 IP、SSH 密码或 API Key**。

---

## 一、快速接手：代码仓库与分支状态（均已推送 GitHub）

另一台设备只需克隆以下两个仓库并切到对应分支即可完整阅读全部源码与测试，**不需要**把本地 736MB 的 `/Users/liudongqi/atoshi` 整个推上 GitHub：

| 仓库 | GitHub 地址 | 当前主开发分支 | 最新 Commit | 基线 | 测试状态 |
|---|---|---|---|---|---|
| **Atoshi 公链** | `https://github.com/ATOSHI-ORG/Atoshi-chain.git` | `feat/v2-10t-warp-hardening` | `ae6fcf6` | 线上安全版 `v20.5.0` (`ec2a95d`) | **必须带 `-tags=test`**：核心包全 PASS（注：`cmd/atoshid`、`wallets/ledger` 为 `v20.5.0` 既有基线失败） |
| **以太坊合约** | `https://github.com/ATOSHI-ORG/Atoshi-ETH-Contract.git` | `feat/v2-10t-hardened` | `435319d` | CertiK 复审版 `dev-aurelia` (`15a71d2`) | `forge test` **150 项单元/fuzz 测试全 PASS** |

> **重要提醒**：
> - `Atoshi-chain` 的 `main` 分支（旧 tag `v21.2.0`）是在 `f173ca7` 分叉出去的旧版本，存在停链隐患且未经审计，**已废弃**；本次 V2 所有开发均基于线上稳定运行的 `v20.5.0` (`ec2a95d`)。
> - 运行 Go 测试**必须**加 `-tags=test`（否则 `x/evm` 会 panic）：
>   ```bash
>   go test -tags=test ./app/... ./x/staking/... ./x/validatorpolicy/... ./x/bridgeadapter/... ./x/warpguard/... ./x/tokenomics/... ./precompiles/staking/...
>   ```

---

## 二、项目背景与主网现状（已脱敏）

### 1. 事故背景与重启方案
- **私钥泄露事件（2026-11-27）**：旧金库合约（`AtosCollateral` 代理 `0xB562C02E69011b35Da88AFAdFB7dAAf44B552Cb9`）被黑客升级并转走约 **2.01 亿枚**旧 ERC-20 ATOS（旧币总量 1,000 亿，`0x4D0528598F916Fd1D8dc80e5f54a8fEEDcFd4b18`）。
- **新币部署**：已部署新版 10 万亿 ERC-20 ATOS（`0x68a15a4eb177Dd8ad1958d8ae25fe35527A61Cc1`，静态不可升级、无 Owner、总量 10 万亿 = 旧币 100 倍），与 Atoshi 公链原生 ATOS 实现 **1:1 锚定**（不再 1:100），开盘基准价 **`$0.0003`**（等价旧币 `$0.03`）。
- **旧币定位**：旧 1,000 亿 ERC-20 保留为社区 Meme 币；另建物理隔离的 1:1 轻桥（以太坊 `LegacyMemeCollateral` ↔ 主链 `ATOSM`），项目方出资约 2.01 亿旧币给历史跨链老用户兜底。

### 2. 主网生产环境现状（来自本地主网部署文档汇总）
- **Chain ID**：`atoshi_88188-2`
- **当前线上版本**：`v20.5.0`（commit `ec2a95d`）；已执行链上升级至 `v20.5`（高度 `960410`），`v21.2` 尚未执行。
- **验证人现状**：当前 7 个主网共识节点，每节点自抵押约 1 亿 ATOS；最低自抵押门槛 1 亿 ATOS（`v20.5.0` 的 `badf1a7` 已在 `x/staking/keeper/msg_server.go` 落地，EVM 质押预编译也走该入口，无法绕过）。
- **Gas 与能量机制（已核对源码）**：
  - 单位：`1 ATOS = 10^18 liao`，`feemarket.min_gas_price = 10^9 liao/gas (1 gwei)`。
  - 能量模块（`x/energy`）目前**仅接在 Cosmos AnteHandler**（`app/ante/cosmos.go`），**未接 EVM `MonoDecorator`**（MetaMask / ERC-20 转账仍直接扣 `liao`）。
  - 能量合格持仓 = `钱包 ATOS + 质押/解押中 ATOS + 委托能量锁仓 ATOS + 钱包 ATOX`（1:1 计入，未领取奖励不算）；门槛 ≥ `30,000` 起步，每 3 万给 `50,000 gas` 上限，24h 线性回满。ATOX 的 10% 转账销毁费不被能量免除。
- **历史废弃合约**：旧 `EmergencyGuard`（`0xC87e...`）已废弃，新部署必须全新创建。

### 3. 全网补偿与经济模型约定
- **快照口径**：以 2026-11-28 03:48 公告为准（被盗前快照 A vs 公告后 4 小时快照 B）。
  - 持仓不变：旧币 1:100 换新币；
  - 期间净新增：老持仓 1:100 + 真实买入美元成本（含 USDT 与 ETH 池按区块价折算）× `1.2` ÷ `$0.0003`；
  - 期间减少：公示后给 10 天补齐窗口，不补按较少值算；
  - 排除：历次黑客及关联抢购地址（13 个）、项目方锁仓/创世/黑洞、全量智能合约地址。
- **双链归户与限流**：
  - 全网去重 `34,737` 户，历史欠账合计约 **`645.29 亿` 新币**（ETH 侧 `442.52 亿` + 主链历史跨链存量 `202.77 亿`）。
  - 补偿统一在 Atoshi 主链生成对应 ATOS（可质押赚 ATOX），跨出至以太坊受 `bridgeOutQuota` 限流（首期 R0 上限 `10,000` 新币，后续随价格/成交量梯度释放；新跨入的新币 1:1 自由累加进出，不受限）。
  - 协议层封死原生 `ATOS` / `ATOX` 进入非白名单智能合约（防止在主链建原生 ATOS Uniswap 池变相套现流出），但主链发行的 Meme 币和普通 ERC-20 完全开放建池与交易。

---

## 三、`Atoshi-ETH-Contract`（分支 `feat/v2-10t-hardened`，`435319d`）已完成清单

基于 `dev-aurelia`（`15a71d2`，含 CertiK 审计及复审全部修复）完成以下改造，**150 项单元/fuzz 测试全过**：

1. **`AtosCollateral.sol`**：
   - 拆分独立 `UPGRADER_ROLE`（交由 48h `TimelockController`）；
   - 新增入向单笔上限 `maxTransferIn`（补齐 CertiK ATO-03）；
   - 新增出向三道熔断（单笔上限 + 每小时限额 + 每日限额）；
   - 新增合约层黑名单拦截（`blockedMessage` + `blockedRecipient`，风控角色可即时拉黑）。
2. **`TokenDVault.sol`**：改为不可升级 + `immutable` 锁仓参数（`9.7 万亿`）+ 接入 `EmergencyGuard` 急停 + `SafeERC20` + 保留 ATO-02 换引擎检查点校验。
3. **`UnlockEngine.sol`**：`ATOS_PER_ERC20: 100 → 1`，10 万亿比例常量（`MINER_CAP = 1万亿`、`TEAM_NUM = 500亿`、`TEAM_DEN = 9.7万亿`、`circulatingSupply` 与价格阈值按新币口径可配置）。
4. **`TeamVault.sol`**：`500 亿`（含 `205 亿` 预留池）+ `SafeERC20`。
5. **`EmergencyGuard.sol`**：静态不可升级，权限拆分（2/3 急停 Safe 只能 `pause()`，3/5 治理 Safe 才能 `unpause()`）。
6. **`LegacyMemeCollateral.sol` & `WarpHypERC20.sol`**：新增旧 ERC-20（1,000 亿）独立 Meme 轻桥合约与 Warp 侧封装合约，与新 ATOS 金库 100% 物理隔离。
7. **`DeployMainnet.s.sol` & `DeployLegacyMemeBridge.s.sol`**：去除旧 `EmergencyGuard` 硬编码复用，内置 48h `TimelockController` 部署与自动交权 + `renounceRole` 自检断言（部署者 EOA 零残留权限）。

---

## 四、`Atoshi-chain`（分支 `feat/v2-10t-warp-hardening`，`ae6fcf6`）已完成清单

已整合我方 M1/M2 改造与同事永强（`feat/self-stake-gov-reward-cap`）的全部提交，共 10 个核心 commit：

| Commit | 内容摘要 | 关键文件 |
|---|---|---|
| `28166ed` | **M1 核心**：修复 `app/post/burn.go`（按 `CtxKeyActualFeePaid` 实付金额销毁）；集成 Hyperlane `x/warp` + 加固 `x/warpguard` + `x/erc20` 动态预编译；协议层原生 `ATOS` 转入合约拦截（`x/evm` + `x/bank` `SendRestriction`）；`x/bridgeadapter` 1:1 锚定 + `bridgeOutQuota` 限流账本 | `app/post/burn.go`, `x/warpguard/`, `x/evm/keeper/native_contract_guard.go`, `x/bridgeadapter/keeper/quota.go` |
| `46f42ee` | **M2 核心**：`#1/#4` 自抵押共识权重 + `MaxValidators=27`（不 fork 外部 SDK）；`#3/#6` 按实际自抵押罚没进 `slash_pool` + 1% 双签 + 修复 unbonded 停链；`#9` 治理 `MsgForceJail` 与 `MsgSpendSlashPool`；`app/upgrades/v21_2/` 升级 handler 与 `StoreUpgrades` | `x/staking/keeper/self_bond_power.go`, `x/staking/keeper/slash.go`, `x/tokenomics/keeper/`, `app/upgrades/v21_2/` |
| `3369af7` | **Review 修复**：IBC 拦截原生 ATOS；`native_contract_guard` 同步拦截 `ATOX` 进非白名单合约；`hyperlane/*` Warp 币默认 18 位元数据；新增 4 个 V2 治理消息（`MsgSetBridgeOutQuota` / `MsgSeedLegacyDebts` / `MsgSetNativeContractGuard` / `MsgSetWarpTokenMetadata`）；`atoshi_v2_guard` 创世导出/导入持久化；guard 读库改用 `NewInfiniteGasMeter` 防预编译 OOG；拆分 `v21_2/constants.go` 与 `params.go` 修复 SemVer 正则解析 | `app/ante/cosmos/reject_atox_ibc.go`, `app/v2guard_genesis.go`, `x/erc20/keeper/dynamic_precompiles.go`, `app/upgrades/v21_2/params.go` |
| `747080d`, `11415c6` | `ErrBridgeOutQuotaExceeded` 错误码改 `27` 避让 `26`；合入 `586afb9`（`destination_gas` + `tier_dispatch_max_fee` 支持 Hyperlane IGP 用户自付过桥费） | `x/bridgeadapter/` |
| `4a1e986` | 加固 `x/warpguard`（强制每个 token 配置显式 ISM、禁止 `custom_hook_id`/`custom_hook_metadata`、修正 upstream `hyperlane-cosmos v1.1.0` nil `math.Int` panic）+ 新增端到端 IGP 用户付费测试 | `x/warpguard/msg_server.go`, `app/igp_fee_e2e_test.go` |
| `d14b46f` | **修复违规后先解押/转委托逃避罚没 Bug**：`x/staking/keeper/slash.go` 新增 `confiscateSelfUnbonding` 与 `confiscateSelfRedelegations`，精准从操作人未到期解押/转委托队列没收进 `slash_pool`，两边普通委托人零损失 | `x/staking/keeper/slash.go`, `x/staking/keeper/self_bond_and_slash_test.go` |
| `d3eabab`, `1b9561c`, `18cb586` | **永强合入（`#2/#7/#8` + 准入白名单）**：新增 `x/validatorpolicy` 准入模块；`app/gov_self_stake.go` 治理按有效节点自抵押计票（委托人权重 0）；`app/distr_self_stake.go` 区块奖励按总质押分；`x/staking/keeper/self_stake_policy.go` 单节点自抵押 ≤ 20% 交易拦截（<5 节点禁为唯一最大）；`app/export.go` 自抵押导出；修复升级块 `ApplyAndReturnValidatorSetUpdates` 发布；策略开关去缓存直读 store | `x/validatorpolicy/`, `app/gov_self_stake.go`, `app/distr_self_stake.go`, `app/export.go`, `x/staking/keeper/self_stake_policy.go`, `x/staking/keeper/unjail_admission.go` |
| `ae6fcf6` | 在 `CancelUnbondingDelegation` 中补上 `requireAdmittedValidator` 准入检查及回归测试 | `x/staking/keeper/msg_server.go`, `x/staking/keeper/self_stake_cap_test.go` |

---

## 五、请 Claude 重点交叉验证的 8 个检查项（Cross-Verification Checklist）

1. **自抵押罚没边界（`x/staking/keeper/slash.go`）**：
   - `infractionHeight` 在双签（违规高度 - 1）与掉线（当前高度 - 2）下筛选 `CreationHeight >= infractionHeight` 是否存在 off-by-one 逃逸？
   - `confiscateSelfRedelegations` 从目标节点扣份额时，如果操作人在目标节点原本也有其他委托，是否会扣到超出原转委托额度的部分？
2. **原生 ATOS / ATOX 禁入合约防线（`x/evm/keeper/native_contract_guard.go` + `x/bank` `SendRestriction`）**：
   - 能否通过 `CREATE` / `CREATE2` 预计算地址先转原生 ATOS 再部署合约、或 `SELFDESTRUCT` 强制塞币、或预编译/内部调用绕过？
   - 正常的 EOA 转账、Gas 支付、质押/分发/银行预编译、以及 Meme/ERC-20 建池交易是否 100% 不受误伤？
3. **跨链出向配额 `bridgeOutQuota`（`x/bridgeadapter/keeper/quota.go`）**：
   - 核查防女巫拆分、新跨入累加、边界回滚（跨出失败时 quota 是否原子回滚）以及与 IGP 用户付费路径的交互。
4. **`x/warpguard` 与 Hyperlane `x/warp` 集成**：
   - 原生 `liao`（ATOS）和 `aatox`（ATOX）是否彻底禁止通过 Warp 跨出？
   - 强制显式 ISM、禁止 `custom_hook_id`/`custom_hook_metadata`、IGP 费用不足时的错误处理是否严密？
5. **自抵押共识权重 + 奖励分离 + 治理计票 + 20% 上限 + 准入白名单联动**：
   - `app/gov_self_stake.go` 配合 Cosmos SDK v0.50 `x/gov` `Tally` 是否存在重复计票、Quorum 分母偏差、或未投票验证人权重泄漏？
   - `app/distr_self_stake.go` 在 `OrderBeginBlockers` 中位于 `tokenomics` 之后、`slashing` 之前，奖励分配与 `CanWithdrawInvariant` 是否完全自洽？
   - `x/validatorpolicy/module.go` 使用 `encoding/json` 而非 `cdc.MustMarshalJSON` 编解码 Genesis，是否会影响外部 CLI / protojson 工具？
6. **`v21.2` 升级 handler 原子性（`app/upgrades/v21_2/upgrades.go`）**：
   - 升级块 `StoreUpgrades{Added: []string{"warp", "validatorpolicy"}}`、参数迁移、准入初始化、以及当块 `EndBlock` 下发自抵押权重给 CometBFT 的完整时序是否正确？
7. **以太坊合约（`Atoshi-ETH-Contract`）**：
   - `AtosCollateral` 三道熔断、黑名单、storage `__gap` 布局是否安全？
   - `TokenDVault` 不可升级化后，与 `UnlockEngine`（UUPS 可升级）的 ATO-02 检查点交互是否完全兼容？
   - `LegacyMemeCollateral` 与新 `AtosCollateral` 是否彻底隔离，无重放风险？
8. **主链 `MsgForceJail` 与 `x/validatorpolicy` 的交互**：
   - 核对 `MsgForceJail` 强制下线节点后，治理计票、准入名单与 `Unjail` 的协同逻辑是否一致。

---

## 六、上线前尚未完成的阻塞项（TODO）

1. **🔴 填入验证人准入白名单**：`x/validatorpolicy/types/keys.go` 中 `chainAdmissions["atoshi_88188-2"]` 目前故意留空（且未配测试网 chain_id）；**上线/预演前必须填入对应链的验证人 `valoper` 地址，否则升级会中止**。
2. **🔴 冻结最终补偿与 Meme 快照名单**：待财务终审 15 个疑似大户归属 & 确认主链补偿 ATOS 的出资池后，写入升级 handler 或治理批量脚本（`MsgSeedLegacyDebts`）。
3. **🟡 确认升级名称**：评估是否将 `v21.2` 重命名为 `v21.3`（避免与废弃的旧 `v21.2.0` tag 混淆），并按需清理 `docs/` 下永强带入的 18 份历史草稿。
4. **🟡 以太坊多签与测试网演练**：创建 3 个硬件钱包 Safe 多签（3/5 治理、2/3 急停、3/5 收款）、换 5 把全新 Validator 密钥部署新 3-of-5 ISM → Sepolia + Atoshi 测试网全链路压测 → 第三方安全审计。
