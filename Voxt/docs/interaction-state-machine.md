# 交互状态机改造：J1–J5（设计与进度）

本文是 J1–J5 核心交互改造的工作文档：它对照需求和 `main`（`448cb1428`）的现状，列出差异、取舍和分阶段计划。每完成一个阶段，更新本文的“进度”和 [behavior.md](behavior.md)。

## 术语

| 需求里的名字 | 代码里的名字 | 说明 |
| --- | --- | --- |
| Dictate / 听写 | `store.KindTranscribe` | 说什么输入什么，可选清理 |
| Translate / 翻译 | `store.KindTranslate` | 翻译语音或选区 |
| Ask / 提问 | `store.KindRewrite` | 语音是指令，选区是上下文；沿用 Rewrite 的配置、模型和历史类型 |
| Rewrite（结果操作） | `store.KindRewrite` 的追问 | 对刚生成的结果提修改要求，不是第四种录音模式 |

## 现状与需求的差异

### 1. 功能在启动时固定

`session.StartRequest.Kind` 在 `Manager.Start` 写进 `run.req`，之后约 40 处按它分支：

- **启动时**：`resolve` 按功能打开模型（Transcribe 走 `resolveIndependent`，ASR 和清理用的 LLM 分开准备；其他走 `resolveCombined`）；Rewrite 在录音的同时读选区和剪贴板图片（`run.main`）；Translate 有选区时不录音（`firstState`）。
- **录音中**：只有 Transcribe 会提前清理（`earlyclean.go`、`livepolish.go`、`headstart.go`、`run_audio.go`）。
- **录音后**：`run.main` 按功能进入 `transcribe` 或 `write`；`writeInput`、`finish`、`keep`（历史）、`lacks`、`Manager.Background`、`Snapshot.CanStop` 都读功能。

**需求**：同一次录音里可以切换 Dictate / Translate / Ask，结束时按最新意图生成，语音不用重说。

### 2. 录音中其他功能的快捷键是“结束”

`hotkey.Route` 在 Recording 阶段把任何功能的快捷键都当作 Stop（“common stop”）；开了“严格快捷键”时，只有本功能的快捷键结束，其他的被忽略。录音中没有 Tab 绑定。

**需求**：当前功能的快捷键结束录音，另外两个功能的快捷键切换到对应模式；Tab 循环切换。

### 3. 写入目标与结果路由

`deliver.Insert` 写入前读一次焦点元素（`textio.focus`），写入后检查字段是否变化（`VerifyMS`）。目标只用 App（PID、bundle）识别，不记录是哪个输入框、光标在哪。结果要么自动插入，要么进答案卡片（按每个功能的“在卡片里显示结果”开关），卡片里由用户 Insert / Copy。

**需求**：在触发时记下目标（输入框身份、光标或选区），按四类目标（空光标、可写选区、只读选区、无目标）决定自动 Insert、确认 Replace 还是只能 Copy；写入前最后一刻再核对一次。

### 4. 没有撤销宿主应用里的写入

现有的撤销只针对 Tasks 的文件改动（`tasks_undo.go`、`internal/foldersnap`）。插入或替换后，Voxt 不记录写入前的文本和选区，也无法撤销。

**需求**：每次写入留下写入记录；Undo 恢复写入前的文本和选区，并回到正确的再次提交动作（Insert 还是 Replace）。这需要扩展 Swift helper 的 text I/O 协议，是风险最高、最依赖真机验证的部分。

### 5. 结果卡片的单字母键

答案卡片现在是 `c` 复制、`r` 插入（#4127），只在指针停在卡片上时绑定（wall 146），用带 generation 的绑定 id 防止过期事件（`hotkey.CardBindings`、`cardHotkeyGeneration`）。

**需求**：Enter 提交（Insert / Replace），C 复制，L 切换语言，R 改写，M 更多，U / Esc 撤销。`r` 的含义从“插入”变成“改写”，和官方 #4127、#4798 讨论的行为冲突，需要在 PR 里说明。

## 取舍

1. **初始功能和当前意图分开**：`run.req.Kind` 保持为初始功能（启动时的决定都按它），新增受 `Manager.mu` 保护的当前意图；录音后的分支一律读当前意图。这样录音中途的后台任务（提前清理、读选区）不会和切换产生数据竞争。
2. **切换后作废旧意图的后台工作**：从 Dictate 切走时，停掉提前清理并换一个新的 LLM context，它们迟到的结果不会被使用；按新意图重新解析语言模型。
3. **切到 Ask 时才读选区**：Dictate 启动时不读选区（读选区可能要发 ⌘C）。切到 Ask 时，选区通常还在原处，此时再读，和 Ask 本身在录音中读选区的做法一致。读不到就按无选区处理，并在快照里如实反映。
4. **严格快捷键保留旧语义**：用户开了“严格快捷键”时，其他功能的快捷键仍然不起作用（不切换），尊重用户的显式设置；默认情况下按需求切换。
5. **开始录音的那个键总是结束**（真机测试后按用户要求调整，和需求原文“另外两个功能的快捷键切换”有出入）：比如按听写开始、Tab 切到翻译以后，再按听写的键是结束并按翻译处理，而不是切回听写。当前模式的键同样结束；只有第三个功能的键切换。要回到开始时的功能，用 Tab。
6. **不新增长按 / 短按的时长判断**：切换只由用户按了哪个功能的快捷键（或 Tab）决定。

## 分阶段计划

| 阶段 | 内容 | 验证 |
| --- | --- | --- |
| 1 | 本文：现状、差异、取舍 | 评审 |
| 2 | 录音中切换意图：`Manager.Switch`、当前意图、作废旧任务、快捷键切换、Tab、胶囊显示当前模式 | `internal/session`、`internal/hotkey` 单元测试，`app` 端到端测试，**真机：录音中按 Tab 和另一个功能的快捷键** |
| 3 | 目标识别与结果路由：触发时记录目标，四类目标的 Insert / Replace / Copy，写入前再核对 | 单元测试 + fake helper；真机：文本编辑器、网页可编辑区、只读网页、聊天输入框 |
| 4 | 写入记录与 Undo：helper 协议扩展（Go + Swift），Insert / Replace 的精确撤销 | helper 测试 + 真机 |
| 5 | 结果工具：Enter / C / L / R / M / U，语言切换和对结果改写，结果版本 | 单元测试 + 截图 + 真机 |
| 6 | 文档、`behavior.md`、`testdata/behaviours.tsv`、手动测试清单、可下载的测试构建 | 评审 |

## 进度

- [x] 阶段 1
- [x] 阶段 2：代码和自动测试完成（`Manager.Switch`、`Snapshot.StartKind` / `Switchable`、`hotkey.Switch` / `Switching`、Tab 的 `mode.next` 绑定、`app/session_switch.go`），真机测过 Tab、快捷键切换、长按松开（12-22）；“文本编辑”里切到提问读选区待确认。真机测试中修掉的问题：
  - 开始录音的键总是结束（见上文取舍 5）；
  - 录音开始时加入 Tab 绑定，辅助进程清空了按住中的长按，松开不再结束：`HotkeyRecognizer.configure` 保留绑定仍在的长按（Return 结束也受益）；
  - 离开听写后 Head Start 仍在 Stop 时提前请求整理：`Switch` 关掉它；
  - 切到提问时打开提问输入框，和提问快捷键开始时一致；切走时关闭。试过“录音中只显示胶囊、结束后进卡片”，用户决定维持原有的框，跳转的突兀感之后从交互上调整。
- [ ] 阶段 3
- [ ] 阶段 4
- [ ] 阶段 5
- [ ] 阶段 6
