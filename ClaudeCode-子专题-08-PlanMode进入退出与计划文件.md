# ClaudeCode 子专题 08：Plan Mode 进入/退出与计划文件

## 核心结论

Plan Mode 是“先规划后实施”的状态机，核心由三个文件协作：
- EnterPlanModeTool
- ExitPlanModeV2Tool
- plans.ts

## 1) 进入 Plan Mode

文件：`restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts`

关键点：
- `call`：`restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:76`
- 将权限模式切到 `plan`
- 返回明确约束：先探索/设计，不直接实施

## 2) 退出 Plan Mode

文件：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`

关键点：
- 校验当前模式必须是 plan：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:194`
- 读取计划文件：`:245`
- 对 teammate / leader approval 有特殊流程

## 3) 计划文件生命周期（plans.ts）

文件：`restored-src/src/utils/plans.ts`

关键函数：
- `getPlanSlug` `:32`（会话级 slug）
- `getPlansDirectory` `:79`
- `getPlanFilePath` `:119`
- `getPlan` `:135`
- `copyPlanForResume` `:164`
- `copyPlanForFork` `:239`
- `persistFileSnapshotIfRemote` `:360`

## 4) 远程/恢复补偿

为了避免计划文件在远程会话或恢复场景丢失，系统有：
- file snapshot
- 从消息历史恢复 plan 内容

相关逻辑在 `plans.ts` 的 `recoverPlanFromMessages(...)`。

## 5) 设计价值

1. 把“计划文本”做成文件化资产（可追踪、可恢复）
2. 把“进入/退出计划态”做成显式工具动作
3. 对多代理协作增加审批链路，减少失控实施

## 6) 建议联读

- `restored-src/src/utils/planModeV2.ts`
- `restored-src/src/utils/permissions/permissionSetup.ts`
- `restored-src/src/utils/sessionStorage.ts`

## 第三级补充：时序图（文本版）

进入计划阶段
-> `EnterPlanModeTool.call` 切换权限模式到 plan
-> 读取/编辑计划文件（plans.ts 提供路径与内容）
-> `ExitPlanModeV2Tool` 校验当前在 plan mode
-> 读取 plan 内容并触发审批逻辑
-> 通过后退出 plan mode，进入实施阶段

关键状态点：
- 进入 plan：`restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:76`
- 退出校验：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:194`
- 读取计划文件：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:245`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `EnterPlanModeTool.call` | 进入 plan 模式并切换权限上下文 | `restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:76` |
| `ExitPlanModeV2Tool.validateInput` | 校验仅在 plan 模式调用退出工具 | `restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:194` |
| `ExitPlanModeV2Tool.call` | 退出 plan、读取并处理计划内容 | `restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:242` |
| `getPlanSlug` | 会话级计划 slug 管理 | `restored-src/src/utils/plans.ts:32` |
| `getPlansDirectory` | 计划目录解析与创建 | `restored-src/src/utils/plans.ts:79` |
| `getPlanFilePath` | 获取计划文件路径 | `restored-src/src/utils/plans.ts:119` |
| `getPlan` | 读取计划文件内容 | `restored-src/src/utils/plans.ts:135` |
| `copyPlanForResume` | resume 场景计划恢复 | `restored-src/src/utils/plans.ts:164` |
| `persistFileSnapshotIfRemote` | 远端会话计划快照落盘 | `restored-src/src/utils/plans.ts:360` |
