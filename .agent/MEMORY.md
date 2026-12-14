# Active Tasks

- [x] Issue #1：当前会话没有旧版独立版本时隐藏“版本”页签，保留历史版本访问与恢复入口。
- [x] PR #2：合入 Markdown 提问气泡的换行与块间距修复，核对客户端产物和排版。
- [x] 回答分支与上下文隔离：同一道提问仅选中一个回答；切换时只显示所选分支的后续消息，继续追问只向模型发送该路径，切回可恢复原分支。
- [x] 排查严重逻辑错误：跨宿主重答写回与同步入队失败回滚均在持久化锁内校验原快照；旧写入返回 409，保留已确认的并发编辑。
- [x] 优化删除消息的动画与交互：宿主确认后可见行在 160 ms 内淡出、收拢，减少动效时直接更新；合并双击，校验确认框打开时的回答 ID，刷新超时时提示删除已保存。
- [x] 修复跨宿主重答归属竞争：保护入队前和生成中的分支，验证明确取消、迟到入队、热卸载和进程退出。
- [x] 锁定回答编辑器打开时的回答和正文；切换到另一回答或被其他窗口先行修改时保留草稿、拒绝覆盖。
- [x] 核查跨宿主冷读和滞后内存日志。真实双宿主验证了重答期间拒绝编辑、真实取消落盘后允许编辑；提交分支切换前再次检查待发送的追问。

# 历史决策与踩坑索引（L1 指针，格式：`[日期] 主题 -> commit <短哈希> | 文件:行`）

- [2026-12-14] Issue #1 按会话隐藏无旧版历史的“版本”页签，状态未知时保留入口；251 项通过、1 项符号链接权限跳过 -> commit 4cd6656 | plugin.client.js:511
- [2026-12-14] PR #2 修复 Markdown 提问气泡行距，隔离 Edge 实测段间距 8px、普通文本及代码保留换行，240 项通过、1 项跳过 -> commit 3196484 | plugin.client.js:5270
- [2026-12-10] 从原始持久日志核对其他宿主的重答并在写前复查入队。240 项通过、1 项文件符号链接权限跳过；隔离 DSH 双宿主和 Edge 分支、删除验证通过 -> commit 08c961d | lib/index.js:251, lib/session-record.js:45
- [2026-12-10] 编辑器按回答保存草稿，按回答身份和原文版本核对写入 -> commit 8a33c92 | plugin.client.js:2957, lib/index.js:985
- [2026-12-10] 进程级重答归属、取消和中断恢复，双进程退场及真实 DSH 引擎验证 -> commit 6f1b64a | lib/index.js:247, lib/retry-owner.js:16
- [2026-12-10] 删除已确认后淡出收拢；过期删除确认按回答身份拒绝 -> commit 77d8c27 | plugin.client.js:1194
- [2026-12-10] 写入及回滚在状态锁内校验选中路径的原始快照，保留跨宿主已提交编辑 -> commit ffd0f1a | lib/state-store.js:148
- [2026-12-10] 回答分支恢复、旧选择首次追问和未挂载行隐藏（218 项通过、1 项符号链接权限跳过；隔离 DSH 引擎和 Chromium 通过）-> commit fd4a316 | lib/in-session-context.js:39, lib/index.js:1851, plugin.client.js:1185
- [2026-11-25] 接入 agent-coding：AGENTS.md + 本文件，133 项通过（已知失败 2 处留待切片）-> commit 9004bd7 | AGENTS.md
- [2026-11-25] 修复自动化会话无人工消息时「重新生成」报"没有可操作的提问"（19 项新增回归，全量 209 通过）-> commit cb0a0ca | lib/index.js, lib/in-session-context.js
- [2026-11-25] 推送 GitHub 并 `npm run sync -- desktop` 同步 20 个文件（SHA-256 与仓库一致，209 通过）-> commit 2fe6562 | scripts/sync-profile.mjs

# 经验与交接（Agent 自主维护）

- **会话版本页签**：只在状态确认无其他独立 session 时过滤共享 View 列表；未知状态保留入口，若当前选中的页签被隐藏则切回 Chat。
- **提问气泡**：Markdown 覆盖层与普通气泡共用基类。用双类选择器覆盖 `pre-wrap`，避免渲染器插入的块间换行显示为空行。
- **跨宿主重答**：DSH 冷读会为仍在运行的轮次补上中断标记。其他宿主修改分支时须以同一份原始持久日志判定结束、选定目标并生成写回内容；本地入队情况在写回前复核。
- **同轮草稿**：旧格式的多个回答可能共用轮号及完全相同的正文。编辑时按回答 ID 保存草稿，提交时同时核对打开时的原文版本，防止串写和覆盖其他窗口已确认的修改。
- **旧回答分支**：按原始轮次重建旧重答与各自的后续，首次新轮开始时固定旧选择；已保存的旧导入器特征和显式文本备选父边可用于恢复。旧格式没有逐次切换记录，无法判定的已保存归属沿用原选择；页面整轮可见性跟随会话状态，独立于回答行是否挂载。
- **本地插件更新**：真实 desktop profile 必须通过 `npm run sync -- desktop` 复制运行文件，构建仓库本身不会更新已安装副本；同步后逐文件比对 SHA-256，宿主需完全退出后重开才加载。
- **自动化重答输入身份**：人工提问 `turn.user` 与轮次发起输入 `turn.input` 必须区分；自动化用 `schedule` 来源，早期失败可从持久 inbox claim 恢复；同轮后续人工 steer 及其编辑不能覆盖原输入 ID/来源/内容，pending 与模型历史须以原输入关联。
- **宿主/客户端边界**：`package.json` 宿主入口 `lib/index.js`；`plugin.client.js` 是宿主提供 React 的客户端源，`scripts/build-client.mjs` 包装成 IIFE 写入 `lib/client.js`。改源后必须构建，不能手改生成文件或用 ESM 语法直接检查源。
- **同会话回答路径**：`lib/index.js` 用原 agent 的 `followup` 重答；`lib/in-session-context.js` 管理选中回答与后续消息。保留 DSH 原始追加式日志；版本树导航只处理既有会话，普通重答不新建/归档会话。
- **持久化与兼容**：`lib/state-store.js` 存 `~/.dsh/message-toolbar/state.json`（schema 1）；`lib/durable-state.js` 负责校验、跨进程锁、合并与原子替换。成功确认前需 flush；损坏或未知状态要报错保留，不能清空重建。
- **鉴权与撤销**：`lib/index.js` 通过 `webServer.register` 注册 `/message-toolbar` 且 `auth: 'required'`，保留 peer 校验；`lib/workspace-revert.js` 的磁盘撤销独立于回答选择，需显式用户操作与路径内容校验，切换回答 ≠ 自动回滚文件。
- **验证边界**：`package.json` 只有 `build`/`sync`/`prepack`，旧文档里的 `npm test` 不适用；实际回归是 `test/*.test.mjs`（Node 测试运行器 + 隔离 home）。`test/`、`docs/` 本地忽略；`scripts/sync-profile.mjs` 会写真实 profile，常规验证不跑它。
