# 交互状态机改造：J1–J5（设计与进度）

本文是 J1–J5 核心交互改造的工作文档（对应 issue [#5577](https://github.com/sgl-project/sglang-omni/issues/5577)）：它对照需求和 `main`（`448cb1428`）的现状，列出差异、取舍和分阶段计划。每完成一个阶段，更新本文的“进度”和 [behavior.md](behavior.md)。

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
  - “文本编辑”里切到提问能读到选区（12-22 确认）。
- [ ] 阶段 3：代码和自动测试完成，待真机。用户的决定（12-22）：
  - 等结果时切到别的 App 并点进输入框：**维持现状**，自动写入写进新的输入框（10-18 的需求）；
  - 同一个 App 里光标移动：自动写入**只看 App，不看光标**；
  - 可编辑输入框里有选区时听写或翻译：**先进卡片，确认后替换**；
  - 选中一小段文字后按转录键原来会被“选中加词典”（behavior.md 7.14）拦下：**听写优先**，去掉转录键的这条路（`app/dictionary_selection.go` 及其测试、三条中文文案），以后如需要再另给入口；
  - “有选区”分成**可编辑**和**只读**：只读选区（网页正文、PDF）结果进卡片，主操作是复制；
  - 按“替换”时选区已经变了（点到别处、换了 App、选了别的字）：**不替换，改为复制**，卡片提示“选区已经变了，已复制”；
  - 按得太短、按住了一直没出声，都算“没说话”；
  - 直接按翻译键时有选区：保持立刻翻译、不录音；无选区翻译说的话：照旧直接插入；提问的规则不变；
  - 录音时的选区引用：用户之后设计，这次先在结果卡片里引用。
  - 新会话开始时**关掉旧的结果卡片**，屏幕上一次只有一张（12-22，真机发现听写也出卡片后会叠很多张）。替换了“听写不动卡片”（许愿墙 116）和“旧卡片等新会话结束后回来”（#4013）；保留：回答还在写时的后台规则，提问卡片还在等指令时不关（许愿墙 158、177），卡片里的追问不算新会话。`app/session_control.go` 的 `startSessionID`。
  - 真机发现结果进卡片时旁边的胶囊小窗口闪一下：整理或翻译结果流进卡片时会话还没结束，`pillModeNow` 把它当成卡片旁的另一个会话。会话自己的结果进卡片（`Snapshot.Card`）时不再显示（回归 `TestNoPillBesideItsOwnCard`）。

  规则对照（三个功能都分有选区、无选区）：

  | 情况 | 结果 |
  | --- | --- |
  | 有选区 → 听写，没说话 | 原文不动 |
  | 可编辑选区 → 听写，说了话 | 进卡片，引用选区，按钮“替换” |
  | 只读选区 → 听写，说了话 | 进卡片，引用选区，主操作复制 |
  | 无选区 → 听写，说了话 | 直接插入 |
  | 有选区 → 切到翻译，没说话 | 翻译选区，进卡片：可编辑“替换”，只读复制 |
  | 有选区 → 切到翻译，说了话 | 只翻译说的话，进卡片，引用选区：可编辑“替换”，只读复制 |
  | 有选区 → 直接按翻译键 | 立刻翻译选区，进卡片：可编辑“替换”，只读复制 |
  | 无选区 → 翻译，没说话 | 什么都不发生（“没听到声音”） |
  | 无选区 → 翻译，说了话 | 直接插入（翻译自己的卡片开关仍有效） |
  | 提问 | 不变：选区当上下文，进卡片；可编辑“替换”，只读复制 |

  实现：
  - 语音会话开始时读一次焦点元素（`run.readStartFocus`，`textio.focus`，和录音并行，最多等 1 秒），记下可编辑选区的位置（`Snapshot.OverAt`）。听写还只用辅助功能读一次选区文字（不按 ⌘C、不动剪贴板），用于卡片引用（`Snapshot.Over`）；焦点元素不可编辑而读到了文字，就是只读选区（`Snapshot.ReadOnly`）。
  - 录音中切到翻译时开始读选区（`Switch`，和切到提问一样）；没说话时（太短、无声、识别为空，`run.quietOK`）翻译选区，说了话时翻译说的话、结果盖在选区上（`run.overSelection`）。
  - 翻译和提问的选区由 `deliver.Check`（Replace）分可编辑、只读；卡片打开时也查一次（语音会话），从卡片再跑一次时沿用。
  - 卡片：`Snapshot.Replace` 时按钮写“替换”，按下走 `deliver.Request{Replace, Over}`：选区不在原来的位置（`deliver.ReasonSelectionChanged`）、换了 App、焦点不可编辑，都改为复制并提示。`Snapshot.ReadOnly` 时卡片的 R 是复制。引用用提问卡片已有的“Selected text”块。
  - 回车作为卡片主操作的键放在阶段 5（结果工具）：卡片是不抢焦点的浮窗，回车绑定会拦下前台 App 的回车。现在 R 是主操作（替换、插入，只读时复制），C 是复制。
  - 真机测试（12-22）：听写完按 R 没反应，要点一下卡片才行。原因是卡片的 R / C 只在鼠标停在卡片上时绑定（许愿墙 146：一直绑定会抢走用户在别的 App 里打的 r、c），鼠标不在卡片上时 R 进了前台 App。用户决定：确认卡片的按键放到阶段 5 和 Enter 一起定，这次不动。

  测试：`internal/session/target_test.go`（`TestDictateOverASelection`、`TestDictateOverASelectionCardOn`、`TestDictateOverAReadOnlySelection`、`TestTranslateAReadOnlySelection`），`internal/session/switch_translate_test.go`（`TestSwitchToTranslateWithASelection`），`internal/deliver`（选区还在、已变、位置未知），`app/session_e2e_replace_test.go`（`TestDictateOverASelectionReplaces`、`TestReplaceAfterTheSelectionChanged`），`app/overlay_card_keys_test.go`（`TestAnswerCardKeysReadOnlySelection`）；改了期望的旧测试：`TestWrite`、`TestShowCard`、`TestDeliverWhereTyping`、`TestSceneWrite`、`TestWriteCancel`、`TestTranslateSelectionEndToEnd`、`TestTranslateFailureRetry`、`TestRemoteModelEndToEnd`、`TestOverlayFlows`、`TestCopyResult`（改成听写）、`TestRewriteCardKeepsOneLayout`（按钮名可为“替换”）。
- [ ] 阶段 4
- [ ] 阶段 5
- [ ] 阶段 6
