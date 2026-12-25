# Multi-Project Agent Handover Hub

本仓库用于跨设备 / 跨 Agent（Claude / Codex / Antigravity）无缝交接各个项目的完整上下文，按项目拆分为独立目录，**严禁在任何文档中写入真实密钥、Token 或密码**。

## 项目目录索引

| 项目 | 交接文档 | 当前状态 | 最后更新 |
|---|---|---|---|
| **Loka Twin / LokaChat** | [projects/loka-twin/HANDOVER.md](./projects/loka-twin/HANDOVER.md) | 活跃开发（`feat/twin-v2` / `feat/twin-v2-ui`） | 2026-12-25 |
| **Behavioral Data Pipeline（行为模型数据工程）** | [projects/behavioral-data-pipeline/HANDOVER.md](./projects/behavioral-data-pipeline/HANDOVER.md) | V2.1 前 79 本（35,887 条）已交付 GPU，第 80 本暂停待续 | 2026-12-25 |
| **Hetu PoCI（因果推理挖矿共识）** | [projects/hetu-poci/HANDOVER.md](./projects/hetu-poci/HANDOVER.md) | 核心架构与 H100 最小闭环已通过，文档已推 `hetu-pouw` 的 `feat/hetu-poci-spec`，待 Codex 跑 Bench 1–4 | 2026-12-25 |
| **Atoshi V2（10万亿重启/合约加固/公链重构）** | [projects/atoshi-v2/HANDOVER.md](./projects/atoshi-v2/HANDOVER.md) | 合约 (`435319d`) 与公链 (`ae6fcf6`，含永强准入/治理/奖励/20%上限) 已合并推远端，待交叉审计与填入准入名单 | 2026-12-26 |

---

## 另一台设备让 Claude 接手的标准开场 Prompt

在另一台设备上把本仓库 `git clone` 下来（或把目标项目的 `HANDOVER.md` 发给 Claude）后，直接发下面这段话即可无缝续接：

```text
请先完整阅读 `projects/loka-twin/HANDOVER.md`（以及里面提到的代码仓库和分支），对齐当前架构、已完成功能、产品约定和避坑清单，然后告诉我你已经理解了当前状态，等我下达下一步任务。
```
