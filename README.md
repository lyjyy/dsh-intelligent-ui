# dsh-intelligent-ui

[![license](https://img.shields.io/github/license/lyjyy/dsh-intelligent-ui?style=flat-square)](LICENSE)

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的会话内可交互界面插件：模型在对话里**渲染一块面板**（选项卡片、表单、表格、向导、图表、上传、diff、时间线……），然后**阻塞等待**你作答，你的点击/输入作为这次工具调用的结果回传给模型。

和 ChatGPT 的 Intelligent UI 同一思路：不是让模型在文本里描述「你可以选 A 或 B」，而是直接把可点的控件放进对话。

```
模型调用 interactive_ui({ title, elements: [...] })
        ↓
对话里出现一块可交互面板 → 你点击 / 填写 / 提交
        ↓
工具返回 { action, button, values, cancelled } → 模型继续
```

## 安装

```bash
dsh plugin add github:lyjyy/dsh-intelligent-ui
```

装完重启 DSH。之后你不需要关心任何参数——直接说需求，模型的运行时会自己拿到完整契约。

## 能做什么

26 种控件：文本、Markdown、链接、快捷按钮、下拉、单选卡片、多选、开关、滑杆、数字、单行/多行输入、日期、时间、目录选择、文件上传、表单、表格、多步向导、图表（柱/折线/饼/环）、行级 diff、时间线、复选框树、进度条、标签页。

五个工具：

| 工具 | 用途 |
| --- | --- |
| `interactive_ui` | 自己拼控件面板 |
| `interactive_ui_template` | 现成模板：`approval` / `picker` / `plan` / `survey` / `form` |
| `interactive_ui_wait` | 收取一块「先交还控制权、稍后再取」的面板（见下节） |
| `interactive_ui_gallery` | 画一遍全部控件（只读，选型时用） |
| `interactive_ui_history` | 读回你做过的选择 |

几个值得知道的行为：

- **多个面板堆叠时只有最新的那块展开**，旧的自动收成标题行（点 ▾ 可单独展开）；任意面板右上角 ▴/▾ 都能收起/展开。
- **等待作答的面板停在输入框上方，不再躲在「思考」里**（0.15.0）。DSH 把工具卡片塞进可折叠的「步骤过程」分组，那个分组默认收着、内部还只有 400px 高的滚动区——面板放在里面等于看不见。现在待答面板直接停靠到输入框上方，会话里留一行「面板已停靠在输入框上方」；点那行的「就放在这里」可以搬回流内，点面板右上角 ▴ 可以收起成一行看下面的对话。
- **每块作答面板底部都有一个自由备注框**，答案落在 `values.user_note`。选项不合意时不必勉强挑「最不坏的那个」，直接说真正想要什么。
- **填到一半不会丢**：切换页面或刷新回来，面板原样还在（存在浏览器 `localStorage`，7 天过期）。注意它救不了「重启 DSH」——那个换端口后是另一个存储桶。
- **必填项在面板这一侧校验**：空着点提交不会发出去，缺哪几项会列出来。
- **作答后是结构化摘要，不是一段 JSON**：每个问题一行，左边是字段名的胶囊小标签，右边是你选的内容；数字右对齐成列，长备注折成一行点开看全文，原始 JSON 收在 `⧉` 后面。


## 在 `run_code`（PTC）里用面板

这是目前**唯一会真的丢答案**的场景，务必看一眼。

在 PTC 模式下模型只能直接调 `run_code`，面板是程序里的**嵌套调用**，因此它和程序**共用同一份时间预算**：

| 项 | 值 |
| --- | --- |
| `run_code` 默认预算 | **120 秒** |
| `run_code` 预算上限 | **600 秒**（`timeoutMs` 超过会被夹到 600 s） |
| 面板等待上限 | **无**（等你到作答或中断） |

预算耗尽时，嵌套调用随程序一起被拆掉，面板记 `cancelled`。0.13.0 之前模型只会看到
「code run failed (timeout)」，**你的答案就此消失**，这就是「面板只闪了一下 / 只有 Opening…」的真实原因。

两种正确姿势：

1. **抬高预算** —— 面板就是这一轮的重点时：`run_code({ timeoutMs: 600000 })`。
2. **不阻塞**（推荐，跨回合也成立）：开面板时给 `wait_ms`，到点把控制权交还，稍后再收。

```js
// 第一次调用：最多等 20 秒，等不到就交还控制权
const opened = await tools.interactive_ui({
  title: '第 70 波升级批准',
  elements: [ /* … */ ],
  wait_ms: 20000,
})
// -> { action: 'pending', callId: '...' }   面板仍然开着，答案没丢

// 稍后（可以换一个回合）：把答案收走
const answer = await tools.interactive_ui_wait({ callId: opened.callId, timeout_ms: 120000 })
// -> { action: 'submit', values: { … }, settled: true }
```

`interactive_ui_wait` 是幂等的：面板已经答过就反复返回同一个答案；进程重启后认不出的 `callId` 返回 `action: 'gone'`，不会抛错。

## 数据落在哪

| 内容 | 位置 |
| --- | --- |
| 上传的文件 | `<DSH_HOME>/cache/dsh-intelligent-ui/uploads/<callId>/` |
| 作答历史（JSONL） | `<DSH_HOME>/plugin-data/dsh-intelligent-ui/history.jsonl` |
| 填到一半的草稿 | 浏览器 `localStorage`，**不在磁盘上** |

`DSH_HOME` 默认 `~/.dsh`。插件只监听 loopback，非本机请求返回 403。

## 已知限制

- 面板值不跨 DSH 重启保留（浏览器存储按端口隔离，而端口每次重启都变）。
- 默认仍会一直等：不给 `wait_ms` 时面板就是阻塞的，等到作答或你按停止。在 `run_code` 里请按上一节给预算或给 `wait_ms`。
- 进程重启后，`callId` 对应的记录会消失（`interactive_ui_wait` 回 `gone`）；答案仍在 `history.jsonl` 里。
- 只跟随 DSH 的主题 token，不提供独立配色设置。
- 停靠需要宿主提供 `conversation.input.overlay` 槽位并注入 `react-dom`（当前桌面版两者都有）。宿主没有时插件自动退回旧行为：面板渲染在会话流里，不报错。

## 开发

```bash
node test/selftest.mjs         # host 52 项
node test/client.selftest.mjs  # client 73 项
node test/screenshot.mjs       # 截图基线比对（需本机 Chrome）
node test/preview.mjs          # 生成 docs/preview.html 离线预览页
```

**改 `lib/index.js`（host）必须重启 DSH**——ESM 启动时 import 一次就被缓存。**改 `lib/client.js`（浏览器）不用重启**：页面每 4 秒比对 bundle 代次会自己重载，或点输入框右侧的 `⟳`。

截图基线图 `docs/preview-baseline/*.png` 只有跑截图测试时需要，普通使用者可以忽略。

## 版本

当前 **0.14.0**。历史版本见 [Releases](https://github.com/lyjyy/dsh-intelligent-ui/releases)。

## 许可证

[MIT](LICENSE)

---

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
