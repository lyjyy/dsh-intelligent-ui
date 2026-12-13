# 已知问题

## 1. 面板提交后，如果会话已经结束，回答不会开启新一轮对话

**现象**：面板还在等，agent 的轮次已经结束。用户作答后 `/submit` 返回 200，`history.jsonl`
也正常写入，但会话毫无动静 —— 答案既不回显，也不触发新一轮。用户只能自己再发一条消息，
或者干脆另开会话。

**根因**：`lib/index.js:1127` 的 `presentPanel` 用 `Promise.race([answer, timed])` 等答案；
`waitMs` 到点后直接返回 `{ action: 'pending', callId }`，这次工具调用就结束了。
之后用户的 `/submit`（`lib/index.js:543`）走 `settleRecord`（`lib/index.js:399`）：
把 `record.status` 改成 `answered`、写 history、然后 `settle(...)` 掉那个 promise——
但**已经没有人 await 它**。于是答案只活在 `record` 和 `history.jsonl` 里，
不会再作为输入进入会话。

`interactive_ui_wait` 是唯一能把迟到答案捞回来的通道，而它必须由一个**还活着的轮次**调用。

**这不是本插件独有的毛病**：DSH 自带的 `ask_user_question` 走
`userQuestions.answer()` + `attachWait`（Remote 流），同样只在轮次存活期间有用；
轮次结束后提交的答案也不会被回收。所以"提交即续话"属于运行时应当提供的通用能力，
不是这里单点的 bug。

**可行的修法（择一）**

1. **运行时侧（最干净）**：给会话提供"注入一条用户消息并开轮次"的公开接口。当前
   `agents.get(sessionId)` 只返回 Agent 对象，`subagents.sendMessage` 仅限父子会话之间，
   都不够用。插件在 `/submit` 里检测该会话没有活动轮次时，投递一条形如
   「面板《标题》已作答：<values>」的用户消息即可自愈。
2. **插件侧（不动运行时，代价是占轮次）**：agent 在交出 `pending` 之后循环调用
   `interactive_ui_wait` 收尾。缺点是等待期一直占着一个轮次，长等待要反复调用。
3. **最小缓解**：交 `pending` 时在回复里写明"面板仍然开着，答完请再发一条消息让我继续"，
   把续话这一步显式交给用户。

**现状**：未修，2026-11-23 记录。

**相关代码**
- `lib/index.js` — `presentPanel`（约 1090–1146 行）、
  `settleRecord`（399 行）、`POST /submit`（543 行）
- 用户作答的落盘：`~/.dsh/plugin-data/dsh-intelligent-ui/history.jsonl`

## 2. 面板躲在「思考」折叠分组里，看不见（已修 0.15.0）

**现象**：`interactive_ui` 调用后，会话里只看到「正在调用工具」之类的思考文字，
面板本身要手动展开「步骤过程」分组、再翻里面那个 400px 高的滚动区才找得到。

**根因**：面板注册在 `tool.call.toolview` 槽位，宿主把它嵌进可折叠的「步骤过程」分组
（`data-step-process` → `BE0jCW_content`，`max-height:min(400px,50vh)`，默认收着）。
面板 DOM 一直存在、坐标也正常，只是被折在里面。

**修法**：待答面板用 `createPortal` 搬到宿主的 `conversation.input.overlay` 槽位——
输入框卡片顶部那个绝对定位的零高锚点，所以面板浮在输入框正上方、始终可见、不盖输入区。
仍是同一个组件实例，只有一次 fetch、一次 submit、一份 values，不存在两份状态打架。
会话流里那格只留一行「面板已停靠在输入框上方 · <标题>」；点「就放在这里」搬回流内
（并自动展开所在分组），点面板右上角 ▴ 把停靠卡片收到只剩标题行方便看下面的对话
（同时把高度写进 `--iui-dock-space`，让会话底部留出同样的空隙）。

**降级**：宿主没有该槽位或没注入 `react-dom` 时，`dockHosts` 为空 / `canPortal()` 为假，
自动退回旧行为（面板渲染在流里），不报错。

**相关代码**
- `lib/client.js` — `dockTakes` / `dockLayerFor` / `syncDockSpace` / `DockAnchor` / `expandStepGroup` / `noteDocked` / `newestDocked` / `subscribeSettled`

## 3. 折叠按钮点了没反应 / 面板在别处答过后卡死 / 堆叠占屏（已修）

**现象 A**：面板右上角有 ▴，点下去什么都不发生。
**根因**：按钮按 `dockedNow` 显示，真正加 `is-folded` 类的却是另一个条件 `docked`
（还要求 portal 目标存在）。两者不一致时按钮可见、点击进 void。
**修法**：按钮与样式统一读同一个 `isFolded`；并且**任何面板都可折叠**，不只停靠的。

**现象 B**：面板早已被作答（别的标签页、脚本、或宿主超时），浏览器仍显示可填表单，
点 Submit 得到 `409 panel already answered`，而且面板永远收不起来。
**根因**：面板只在挂载时拉一次记录，之后不再回头确认。
**修法**：`/pending` 轮询里「曾出现又消失」的 callId 记为已结算 → 通知面板 → 重读记录
→ 自动变结果摘要。提交收到 409 也走同一条收尾路径，不再当错误展示。

**现象 C**：多个面板同时待答时全部展开，叠起来占满屏幕。
**修法**：`dockOrder` 记录到达顺序，只有最新那块展开，旧的自动折叠。折叠状态改成三态
（`null`=跟随停靠规则，`true`/`false`=用户覆盖），所以点旧面板的 ▾ 能单独展开它，
不会被自动规则压回去。

**踩到的坑**：把 `useEffect` 写在 `if (panel === null) return` **之后** → hooks 数量随分支
变化 → React #310，面板整个渲染失败。所有 hooks 必须提前到任何 early return 之前；
渲染期间也不要 `notifyDock()`（会「渲染另一个组件时更新状态」），改为在 effect 里
`syncDockOrder()`。
- `test/client.selftest.mjs` — dock 的三条用例

## 4. 宿主 0.3.0-rc.1：面板整个不渲染，只剩输入框旁的标题徽章（已修 0.15.0 工作区版）

**现象**：`interactive_ui` 返回 `{ action: "pending", callId }`，输入框右侧出现了带面板标题的
徽章，但**面板本体在页面上根本不存在**——不是被折叠、不是被遮挡，是 DOM 里没有。
`interactive_ui_gallery` 同样「返回 display 却看不见」。`history.jsonl` 不新增（面板从未结算），
`/pending` 里却有这条记录（徽章就是从它来的）。

**排除过的方向**（都实测否掉，别再重走）：

- 插件没加载：否。`conversation.input.right` 上的 PendingBadge 正常渲染，说明 bundle 已
  `__ModuleLoader__.load`、`slots.inject` 可用、`/pending` 轮询通。
- portal 槽位没了：否。`conversation.input.overlay` 在 rc.1 的 `contract/slots.ts` 里仍声明为
  `{ kind: 'list'; scope: 'session' }`，`InputBar` 仍渲染 `data-composer-overlay` 锚点。
- `react-dom` 没注入：否。`dsh-client-ui-react` 的 `provides` 仍提供 `react-dom`（114 个
  `dsh.client` 包里没有一个自己声明它，全靠这一行），`canPortal()` 为真。
- `engines.dsh` 拦住了插件：否。rc.1 的 `unmetRequirements` 只看顶层 `engines.dsh`，
  本包只有嵌套的 `dsh.engines.dsh` → 宿主视为无约束。
- 401 挡住了 `/pending`：**这条是上一轮的误判**。宿主对 GUI 全站要求 Cookie 鉴权，裸
  `curl` 打 `/api/dsh-intelligent-ui/pending` 必得 401；浏览器带着 Cookie，能正常轮询。
  所以「`/pending` 从未观测到该 callId」不成立，不能用它推断面板没注册。

**根因**：宿主 0.3.0-rc.1 重写了工具行渲染。`run_code` 的每个子调用现在挂在
`ProgramCallRow` 的 disclosure 里，而 `DisclosureRow` 是 `{open && children}`——**折叠时子节点
根本不挂载**。`presentation-policy.ts` 里除 `verbose` 外所有视图模式都是
`programCallsOpen: false`，默认展开状态也由 `useDisclosure()` 决定（默认收起）。

模型通过 PTC 调 `interactive_ui`，所以**每一个面板**都是 `run_code` 的子调用 → 每个面板都
落在折叠行里 → `Panel` 组件从未挂载 → 既不会渲染，也不会自己停靠（0.15.0 的 portal 修复
是 `Panel` 内部逻辑，组件不跑就无从生效）。徽章之所以还在，是因为它读的是 `/pending`
接口，与面板是否挂载无关。

**判据（可复现）**：无障碍树里搜面板正文文字（如「PATCH-OK」）为 0 次；手动对那条
「工具调用 ×N」行执行 `ExpandCollapse.Expand` 后，同一段文字立刻出现。

**修法**：新增「流内槽位挂载登记表」。`Panel` 挂载时 `noteMountedSlot(callId)`、卸载时
`forgetMountedSlot`（引用计数，同 callId 双挂载不会互相释放）。`DockAnchor` 订阅
`/pending` 与这张表，为**没有挂载槽位**的待答 callId 渲染替身 `Panel`（`standIn: true`），
放进同一个 `.iui-dock` 容器，于是它出现在输入框正上方，和正常停靠面板位置一致。

替身实例 `standIn !== true` 才走停靠判定，所以永远不会出现「替身再停靠一次」的双份。
替身同样**按 sessionId 过滤**（`conversation.input.overlay` 是 session 作用域）——不过滤会把
别的会话的待答面板显示到当前会话，用户提交不了。这条是实测踩到的：修好之后第一版立刻
把另一个会话 13:0x 遗留的面板显示了出来。

**为什么不是「改宿主」**：这是宿主的既定设计（折叠行按需挂载是性能选择），不是回归。
插件能自己兜住，就不必碰宿主核包。副作用是：面板在流内那一格仍然不可见，但用户要的
「能看见、能作答」由停靠层满足；展开那条程序行后，流内会正常出现一份，此时替身自动让位。

**相关代码**
- `lib/client.js` — `mountedSlots` / `noteMountedSlot` / `forgetMountedSlot` / `slotMounted` /
  `subscribeMounted` / `DockAnchor`（替身渲染 + sessionId 过滤）/ `Panel`（挂载登记、
  `standIn` 跳过停靠）
- `test/client.selftest.mjs` — 「a panel whose stream slot never mounted is stood in for by the dock」
- 宿主侧证据：`@deepseek-ai/dsh-client-ui-tool/src/client/tool/ToolCallTree.tsx`（`ProgramCallBranch`）、
  `components/ProgramCallRow.tsx`、`@deepseek-ai/dsh-client-ui-primitives/src/client/DisclosureRow.tsx`
  （`{open && children}`）、`@deepseek-ai/dsh-client-ui-chat/src/client/presentation-policy.ts`

**记录时间**：2026-12-13。
