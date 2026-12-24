# Loka Twin / LokaChat — 项目交接文档

> **更新日期**：2026-12-25  
> **安全红线**：本文档不含任何真实密钥/Token；所有密钥仅存于服务器 `~/loka-platform/infra/twin.env`。

---

## 1. 代码仓库、分支与部署命令（务必严格遵守）

### 仓库与当前活跃分支
| 模块 | 本地路径 | 活跃开发分支 | 最新本地 Commit | 远端名称 | 保留的历史回滚分支（勿删） |
|---|---|---|---|---|---|
| **后端（Twin + API）** | `~/loka` | `feat/twin-v2` | `e5e781f` | `origin` | `feat/scout-api`（`9550b04`）、`feat/memory-layer`（`33a4470`） |
| **前端（LokaChat Web）** | `~/lokachat-frontend` | `feat/twin-v2-ui` | `e9881b8` | **`org`**（注意不是 `origin`） | `feat/scout-ui`（`839f3ce`）、`feat/twin-sea`（`c7b6afa`） |
| **LokaWorld（外部生态）** | 不修改 | — | — | — | **明确约束：只改 Twin，不动 `lokaworld` 代码** |

### 精确推送与服务器部署命令（禁止裸用 `git push` / `git pull`）
```bash
# 1. 本地推送
cd ~/loka && git push origin feat/twin-v2
cd ~/lokachat-frontend && git push org feat/twin-v2-ui

# 2. 服务器部署后端
cd ~/loka-platform && git pull origin feat/twin-v2 && docker compose -f infra/docker-compose.yml up -d --build twin

# 3. 服务器部署前端
cd ~/lokachat-frontend && git pull origin feat/twin-v2-ui && docker compose -f deploy/docker-compose.yml up -d --build
```

---

## 2. 产品定位、最新 UI 形态与老板战略方向

### 当前产品形态（WorkBuddy 风格主工作台）
参考产品 Demo 仓库：`https://github.com/YingHe-CMYK/lokachat-twin-demo`（在线：`https://yinghe-cmyk.github.io/lokachat-twin-demo/`）以及《分身找人功能设计 1.0.docx》。

1. **极简左侧栏**（只保留必要项）：
   - 顶部：`LokaChat` + `+ 新对话`（创建独立 `session_id`，不再覆盖 `main`）；
   - 中部：**历史对话记录列表**（拉取真实 `/v1/twins/{twin_id}/sessions` 与 `/messages`）；
   - 底部：语言切换（默认英文 `loka.scout.lang = "en"`，右上/左下中英切换）+ 退出登录；
   - **明确不要放在左侧栏的内容**：「嵌套 Agent 与应用」、「外联与对账 / 押注账本」（用户明确嫌乱已删）。

2. **右侧主工作区**：
   - **默认首页 = 与你的分身聊天**：接入真实 `runAgentStream`（支持多会话、流式步骤展示、Gmail/GitHub/Notion/Slack/Drive/Calendar 工具调用、内置云端浏览器抽屉；流式失败自动兜底 `/tell`）。
   - **输入框顶部统一条**（始终可见，无需滚到顶部）：
     - 左侧 3 个 Agent 切换胶囊：**`Find People`**、`Cashflow Exchange`（Demo 预览卡）、**`LokaWorld`**（注意：不加 "Studio" 后缀，也不放 "15D" 胶囊）。
     - 右上角：**探头机器人分身形象**（`public/twin-mascot.webp`）+ **绿色 1:1 相似度百分比角标**，点击随时打开「1:1 分身成长 + 15D 识海」弹窗。
   - **嵌套 `Find People`**：在右侧工作区内以统一嵌套顶栏展示，支持：
     - **找人方向卡（可原地编辑）**：展示/修改找人目标和硬排除条件，附一键微调条件（可干预点）；
     - **真实检索 + 3 道硬门 + 评分**：展示「综合推荐分 X/27」（需求匹配度 × 触达难度 × 当前时机，每项 0–3 分相乘）+ 10 题交叉核验展开 + 公开出处 + 「对的人 / 不合适」反馈微调 + 内置云端浏览器查看 + 「起草与邀请」生成免登录双向接待链接 `#join=<room_id>.<token>`；
     - **明确不要暴露给用户的内部术语**：「押注账本 / 锁定押注 / 跟进复盘 / F×P×T / 不敢猜」（已全部替换为直白文案并移除账本 UI）。
   - **嵌套 `LokaWorld`**：直接全高 iframe 嵌入 **`https://world.loka.global/#studio`**（已实测无 `X-Frame-Options` / `frame-ancestors` 限制），保留左侧栏不消失，顶部附刷新、新标签打开与回对话按钮。

3. **「1:1 分身成长 + 15D 识海」双 Tab 弹窗**（`TwinGrowthModal.tsx`）：
   - **Tab 1（成长与授权）**：1:1 相似度进度条、分身资料编辑、重播 3 步引导、6 个真实一键 OAuth 数据源（Gmail/GitHub/Notion/Slack/Google Drive/Calendar，已连接显示绿色「● 已持久授权 · 自动同步中」）、4 个公开链接输入（保存后后端真实抓取正文并写入 15D 识海，附 `↗` 直链）、已授权外部应用一键撤销。
   - **Tab 2（15D 识海）**：完整保留原有 3D 15D 识海（`MemoryWorkspace` + `Sea3D`），作为二级嵌套视图展示，右侧「浏览记忆」支持流畅滚动与搜索，不重叠。
   - **预留 Tab 3（关系网）**：本次暂不展示，已在组件内预留扩展位。

4. **登录与冷启动**：
   - 登录页保留 Privy（Google / GitHub / Email）居中双栏展示页（已换新版机器人分身视觉）。
   - 被邀请联系人通过 `#join=<room_id>.<token>` 访问时**免登录**直接进入 `ScoutGuestRoom` 双向对话。
   - 仅品牌全新空白账号（0 记忆、未设置目标）才弹出 3 步轻引导；**老用户自动从 `twins` / `scout_profile` / 15D 识海回填数据，绝不强制重新设置，也绝不把老用户分身名默认改成 Nora**。

5. **老板的长期战略方向（供后续规划参考）**：
   - **核心公式**：分身（Twin）+ 模拟（LokaWorld）+ 判断/验证器 = 撮合引擎；
   - **A2A（Agent-to-Agent）找人环境**：每个 Agent 有公开名片与寻址入口（`Agent Card` / `A2A Endpoint`），解决 Agent Swarm 在跨组织找真人/外部能力时的卡点；
   - **三层解耦建模**：后续基建侧把 **上下文（Context）+ 组织（Organization / 编排）+ 关系（Relationship）** 拆成独立层。

---

## 3. 核心代码清单与开放平台 API

### 后端核心文件（`~/loka/services/twin/loka_twin/`）
- `open_oauth.py`：**Twin 开放平台 OAuth 2.0 授权服务器**（`authorization_code` + PKCE S256 + `refresh_token` 轮换 + `revoke`，Postgres 表 `open_oauth_codes` / `open_oauth_grants`，Token 仅存 SHA-256 哈希；预注册 `lokaworld` / `lokalab`）。
- `twin_v2.py`：1:1 相似度计算、主动找人方向与可干预点、3 道硬门 + 需求匹配度×触达难度×时机评分 + 10 题交叉核验 + Postgres `twin_v2_profiles` / `twin_v2_bets`。
- `scout_api.py` + `scout_roster.json`：实时找人引擎（`people_engine.execute_people_search` + 66 人精选目录 + Gmail warm path）与免登录双向接待房。
- `proactive_engine.py`：晨间简报 / 晚间收束（已过滤系统退信/垃圾邮件/过期日程/QA 测试噪声，开头优先提炼当前主线目标）。
- `app.py`：全部路由入口，包括：
  - **Twin 开放平台接口**（独立鉴权，文档见 `~/loka/docs/twin_open_api.md`）：
    - `POST /v1/open/oauth/token`（授权码换 Token / 刷新）
    - `POST /v1/open/oauth/revoke`（撤销授权）
    - `GET /v1/open/twin/profile`（`twin:profile`：公开名片）
    - `POST /v1/open/twin/context`（`twin:context:read`：按议题返回 15D 记忆摘要，**严禁泄露原始邮件正文与私人联系方式**）
    - `POST /v1/open/twin/events`（`twin:events:write`：推演报告回写 15D 识海）
  - **Twin v2 工作台接口**：`GET /v1/scout/v2/state`、`POST /v1/scout/v2/profile`（含后台线程抓取公开链接写入 15D 识海）、`POST /v1/scout/v2/intent`、`POST /v1/scout/v2/feedback`。
  - **OAuth 授权确认管理**：`GET /v1/scout/oauth-apps/client-info`、`POST /v1/scout/oauth-apps/authorize`、`GET/DELETE /v1/scout/oauth-apps/grants`。

### 前端核心文件（`~/lokachat-frontend/src/`）
- `scout/TwinWorkbench.tsx` + `scout/workbench.css`：WorkBuddy 主工作台（极简左侧栏 + 真实分身多会话对话 + 顶部三 Agent 胶囊与右上角探头小人 + 嵌套 `Find People` + 嵌套 `LokaWorld` iframe + 接待消息抽屉 + 云端浏览器抽屉）。
- `scout/TwinGrowthModal.tsx`：1:1 分身成长 + 15D 识海双 Tab 弹窗（含 `useEffect` 表单同步、真实 OAuth 状态、公开链接保存与同步）。
- `scout/ScoutOAuthAuthorize.tsx`：独立 `/oauth/authorize` 授权确认页（兼容独立 Privy 账号体系，新分身内嵌 10 秒简介框）。
- `scout/ScoutGuestRoom.tsx`：受邀联系人 `#join=` 免注册双向聊天页。
- `scout/scoutApi.ts`：所有 Scout / Twin v2 / Open OAuth 前端 API 客户端。
- `twin/TwinEntry.tsx`：Privy 登录页（已换新版机器人分身视觉）及路由分发（`#join=` → GuestRoom；`/oauth/authorize` → 授权页；登录后 → `TwinWorkbench`）。
- `twin/MemoryWorkspace.tsx`：15D 识海组件（右侧浏览列表已扩至 80 条并支持流畅滚动）。

---

## 4. 服务器环境变量清单（`~/loka-platform/infra/twin.env`）

- **开放平台对接 LokaWorld（需与 LokaWorld 后端一致）**：
  - `LOKA_OPEN_LOKAWORLD_SECRET`（32 位强随机密钥）
  - `LOKA_OPEN_LOKAWORLD_REDIRECT_URIS`（可选；默认已内置 `https://world.loka.global/api/auth/twin/callback` 等）
  - `LOKA_OPEN_CLIENTS_JSON`（可选；动态注册其他外部应用）
- **一键 OAuth 数据源（沿用现有）**：
  - `LOKA_GOOGLE_CLIENT_ID` / `LOKA_GOOGLE_CLIENT_SECRET`（回调 `https://chat.loka.global/api/twin/v1/oauth/google/callback`）
  - `LOKA_GITHUB_CLIENT_ID` / `LOKA_GITHUB_CLIENT_SECRET`（回调 `https://chat.loka.global/api/twin/v1/oauth/github/callback`）
  - `LOKA_SLACK_CLIENT_ID` / `LOKA_SLACK_CLIENT_SECRET`
  - `LOKA_NOTION_CLIENT_ID` / `LOKA_NOTION_CLIENT_SECRET`
- **数据库**：所有新增表（`open_oauth_codes`、`open_oauth_grants`、`twin_v2_profiles`、`twin_v2_bets`）启动/首次调用时自动 `CREATE TABLE IF NOT EXISTS`，无需手动迁移。

---

## 5. 关键避坑清单（下一任 Agent 务必注意）

1. **老用户数据回填与禁改默认名**：`twin_v2_state` 必须优先读取现有 `twins.display_name` 和 `scout_profile`，有记忆/数据源的老用户自动 `onboarded = True`，且自动过滤旧注册问卷脏文本（如含 `手头悬着的事` / `干这行`）。
2. **15D 识海弹窗 CSS 覆盖**：`twin-v2.css` 里 `.tv2-root` 默认是 `display: grid; grid-template-columns: 240px 1fr`，在弹窗里必须保留 `.tv2-root.wb-sea-root { display: block !important; grid-template-columns: none !important; }`，否则识海会塌陷成左侧 240px 窄条。
3. **表单异步同步**：`TwinGrowthModal` 必须保留 `useEffect([open, profile])` 同步表单草稿，否则首次异步拉取后输入框为空。
4. **不要暴露内部研发术语**：前台界面不要出现「押注账本 / 锁定押注 / F×P×T / 不敢猜」等晦涩术语；左侧栏不要堆砌过多导航分组。
5. **分支与远端**：前端远端是 `org`，后端远端是 `origin`；推代码前确认不要把任何密钥提交进 Git。

---

## 6. 当前待办 / 后续可推进事项

1. **推送最新本地提交并部署上线验证**：
   - 后端 `feat/twin-v2` 尚有 `e5e781f` 待 push 部署；
   - 前端 `feat/twin-v2-ui` 尚有 `1935652`、`e9881b8` 待 push 部署。
2. **LokaWorld 后端联调**：把 `~/loka/docs/twin_open_api.md` 与 `LOKA_OPEN_LOKAWORLD_SECRET` 交给 LokaWorld 团队，完成 `/oauth/authorize` → `/v1/open/oauth/token` → `/v1/open/twin/context` → `/v1/open/twin/events` 闭环联调。
3. **后续规划功能（按需启动）**：
   - 在 `TwinGrowthModal` 预留的第 3 个 Tab 接入「关系网」图谱；
   - 接入标准 A2A `/.well-known/agent.json`（Agent Card）与 A2A Endpoint；
   - 手机端响应式侧边栏抽屉（当前 `<= 860px` 隐藏了左侧栏，后续可补一个移动端展开按钮）。
