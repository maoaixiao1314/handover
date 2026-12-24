# Behavioral Data Pipeline（行为模型传记与采访数据工程）— 项目交接文档

> **更新日期**：2026-12-25  
> **安全红线**：本文档不含任何真实 API Key、密码或私钥。测试机认证信息仅存于服务器 `.env` 与 `/data/behavioral-runs/_config/llm_config.json`，GPU 机仅使用本地免密 SSH 密钥（`~/.ssh/id_ed25519_gpu`）。

---

## 1. 项目目标与核心背景

构建用于训练 **个体行为预测 / Twin 分身模型**（$P(A_t, M_t \mid H_{<t}, P_t, S_t)$）的多源时序行为数据集（自传/传记 + 深度访谈 + 未来问卷），设计对齐：
- 内部同事基线规范：`behavioral-data-pipeline/docs/01_baseline_pipeline_v1.md`
- 论文参考：`arXiv:2602.17222v1` (*Decoding the Human Factor: High Fidelity Behavioral Prediction for Strategic Foresight*，核心结论：~15–20 维特质为甜点区，标准化 Big Five 数值仅限问卷、文本自传严禁编造分数，判别式多选题最利 RL 训练)。

---

## 2. 仓库、服务器与本地语料拓扑

| 资产 | 位置 / 地址 | 当前状态 / 备注 |
|---|---|---|
| **Pipeline & 可视化工作台代码库** | `/Users/liudongqi/.gemini/antigravity/scratch/behavioral-data-pipeline` | `main` 分支，最新提交 `bb4e6f7`（已推 `origin/main`），纯 Python 3.13 零第三方依赖，13/13 单测通过 |
| **测试部署服务器（工作台）** | `http://195.26.249.192:8100/`（Docker Compose） | 宿主机目录：`HOST_DATASETS_DIR=/data/datasets`、`HOST_RUNS_DIR=/data/behavioral-runs`；Basic Auth 见服务器 `.env`；LLM API 配置热更新存于 `/data/behavioral-runs/_config/llm_config.json` |
| **GPU 训练服务器（Vast.ai 4×H100 80GB）** | `ssh -i ~/.ssh/id_ed25519_gpu -p 12911 root@125.249.86.45`（5.0 TB 磁盘） | 持久化免密公钥存于 `/root/.ssh/authorized_keys2`（防 Vast.ai 后台覆盖 `authorized_keys`） |
| **本地原始语料库（原 Mac）** | `/Users/liudongqi/datasets/` | `gutenberg_bio/` (350MB)、`bettergutenberg_autobiography_txt/` (175MB)、`changelog_interviews_en/` (58MB)、`convokit_news_interview_en/` (9.7MB) |
| **模型同事审计报告（500 条抽样）** | 本目录 [`audit-20261219.md`](./audit-20261219.md)（GPU 完整包见 `/workspace/action-poc/data/autobiography-multitask-v1-audit-20261219/`） | 抽样核验 V1 SFT 数据五大任务缺陷与修复优先级 |
| **Codex 第 80 本断点记录** | 本目录 [`book80-checkpoint.md`](./book80-checkpoint.md)（原 Mac 路径 `/Users/liudongqi/.codex/visualizations/2026/12/18/01a28a3e-536a-7e73-aa9b-5fc6fadbb58e/TXT-V21-rebuild/第80本续做记录.md`） | 同步自 Codex 窗口「查看行为模型审计上下文」 |

---

## 3. 演进历程与最新数据版本（截至 2026-12-25）

### 阶段 A：线上自动化流水线（V1，DeepSeek API 驱动）
- 已完成 Stage 0–8 端到端自动化与 Web 可视化工作台（`bb4e6f7`）：
  - 支持第一人称自传 + 第三人称/亲友整理传记自动传主识别与编者隔离（`resolve_book_subject_and_mode`）；
  - 双硬截断防未来泄漏（年份 `<= target_year` + 段序 `cand_min_ord < target_min_ord`）；
  - Stage 4A 双路画像（事实 + 性格/价值观/行为条件规律）+ 精简导出（去 `metadata`、去 `null`）+ 5 类任务（`action` / `preference` / `dialogue` / `tradeoff` / `motivation`）；
  - `/api/overview` mtime 内存缓存 + Gzip 压缩。
- V1 产出 **198 本自传 / 4,385 条样本** 上传至 GPU `/workspace/data/autobiography_v1/`。
- **模型同事首轮训练反馈**：
  - Base 模型本身底子不错；SFT 掉点、直接 RL 有效；`preference` 准确率从 `83.6% → 94.3%`，但 `dialogue`/`motivation` 语义分下降。
  - 同事出具 500 条抽样审计报告（[`audit-20261219.md`](./audit-20261219.md)），指出核心问题：
    1. **Preference**：53/100 题面自带字母选项且与结构化选项冲突（#1552/#2230/#142），答案位置分布偏斜（D 仅 1/78），干扰项带文字线索；
    2. **Action / Tradeoff / Motivation**：部分输入含后续动作或直接写出所问动机（#1187/#3019）、答案混入事后结果（#917）、先选后改被硬压成一次二选一（#4288）；
    3. **Dialogue**：仅 3/100 连续匹配原文原话，存在把事后叙述改写成当场讲话（#1504）、多轮拼接（#3911）或情境矛盾（#4128）。

### 阶段 B：Codex 按 V2.1 规范从原始 TXT 人工级精修重建（当前最新主线！）
- 在 Codex 窗口「查看行为模型审计上下文」中，与用户逐阶段确认 **V2 / V2.1 规范**（严格落实审计报告修复项：统一事件场景与截点、单份结构化选项防冲突、剥离事后结果与动机泄漏、区分原话/改写与证据等级、Stage 7 选项换序/去画像/三组前史对照）。
- **用户硬性要求**：
  - 由当前主 Agent 直接阅读原始 TXT 生成与复核，**禁止擅自调用 DeepSeek API / Qwen 等外部模型**；
  - **暂不修改线上自动化 pipeline 代码**；
  - 先把前 79 本已完整核对的数据独立打包给模型同事开训，第 80 本起暂停保留断点，后续恢复。

#### 已交付给模型同事的 V2.1 数据包（GPU 服务器，质检全过）
- **路径**：`/workspace/data/autobiography_v2.1_from_txt/first_79_187be86319d8/unseen_person/train_sft.jsonl`
- **SHA256**：`425d493c2c164fb8b32915fb9b5ee66532a1e2bff09014b648828be43f96af6f`
- **规模**：**79 本自传（73 人），共 35,887 条**（已排除全部 1,199 条未完结书选段，**后续累计包严禁与此包直接拼接**）：

| 任务 | 数量 |
|---|---:|
| Action | 26,918 |
| Preference | 2,950 |
| Motivation | 3,578 |
| Tradeoff | 1,416 |
| Dialogue | 1,025 |
| **合计** | **35,887** |

---

## 4. 精确断点与待继续的下一步

### 断点 1：第 80 本自传及剩余 118 本（共 119 / 198 本待续）
- **当前暂停书目**：第 80 本（书号 `156`，*The Life of Bayard Taylor*，共 3,453 行）。
  - 已顺读到第 **3035 行**，正式题面复核到第 **2963 行**，已登记 **891 条**（Action 809 / Preference 40 / Motivation 4 / Tradeoff 36 / Dialogue 2）。
  - 草稿 `draft_156/review` 中共 907 条（含第 2985–3005 行新增的 **16 条待复核**，勿重复追加）。
  - 恢复细节见 [`book80-checkpoint.md`](./book80-checkpoint.md)（注意：原工作副本 `TXT-V21-rebuild-Taylor` 与离线状态 `drivers-private.jsonl` 目前存在原 Mac 的 `~/.codex/visualizations/2026/12/18/01a28a3e-536a-7e73-aa9b-5fc6fadbb58e/` 下；如果在新设备继续第 80 本，需先同步该目录或从 GPU 服务器已有累计基准 `187be86319d8` 续作）。
- **注意 Token 成本**：逐本由主 Agent 精读 198 本 Token 消耗极大（79 本已耗尽大量额度），建议后续与用户确认策略：
  1. 先等模型同事用 **已交付的 79 本（35,887 条）** 跑出新一轮训练/RL 评测结果；
  2. 根据评测反馈决定是继续人工级精修第 80–198 本，还是将 V2.1 规范反哺回线上自动化 pipeline 批量跑剩余 119 本与访谈数据。

### 断点 2：采访数据（Interviews）
- 访谈语料（`changelog_interviews_en`、`convokit_news_interview_en` 等）此前未上传 GPU，用户明确表示**访谈数据后续需按新规范重新生成后再同步**。

---

## 5. 关键约定与避坑清单（新设备 Claude 必读）

1. **严禁未经用户明确同意调用 DeepSeek API 或其他付费模型 API**（用户在 Codex 曾因被擅自调 API 强烈不满）。
2. **严禁伪造数据或编造 Big Five 数值**：文本自传中无心理量表，所有特质与行为规律必须有截点前原文逐字依据；禁止从单次孤立情绪推断稳定性格。
3. **防泄漏铁律**：
   - 任何决策的 `profile` / `history` / `context` 不得包含事后结果、事后反思、编者序言或传主去世信息；
   - `preference` 严禁在题面与结构化 `options` 重复列选项导致字母冲突；
   - `motivation` 严禁在情境描述中直接泄露所问动机。
4. **纯英文语料保持纯英文输出**：英文自传/访谈抽取的数据字段禁止混入中文；中文仅用于与用户交流和工作台 UI。
5. **安全规范**：严禁将任何 API Key、密码、SSH 私钥写入 Git 仓库或交接文档；`runs/` 与 `datasets/` 不入库。
