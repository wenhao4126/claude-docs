# Claude Code 上下文管理机制分析（claude-code-sourcemap）

## 1. 总览

本项目的“上下文管理”可以分成三层：

1) Prompt 组装层
- 负责 system/user/systemContext 的拼接
- 主要在 `queryContext.ts`

2) 计划模式层（Plan Mode）
- 负责“先规划后实现”的状态切换与计划文件管理
- 主要在 `EnterPlanModeTool` / `ExitPlanModeV2Tool` / `plans.ts`

3) 任务层（Task）
- 负责会话内可追踪任务状态（pending/in_progress/completed）
- 主要在 `utils/tasks.ts` 与 `utils/task/framework.ts`

## 2. Prompt 上下文拼装（queryContext）

核心文件：`restored-src/src/utils/queryContext.ts`

### 2.1 fetchSystemPromptParts
- `restored-src/src/utils/queryContext.ts:44`
- 拉取三段关键上下文：
  - defaultSystemPrompt
  - userContext
  - systemContext

### 2.2 customSystemPrompt 分支
- 当有 customSystemPrompt 时，跳过默认 system prompt 与 systemContext 组装
- 见 `restored-src/src/utils/queryContext.ts:34`

### 2.3 side question fallback
- `buildSideQuestionFallbackParams(...)` 用于特殊分支（例如恢复后 fallback）
- `restored-src/src/utils/queryContext.ts:88`

## 3. Plan Mode：进入、退出、落盘

### 3.1 进入 Plan Mode
- 文件：`restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts`
- 核心：
  - 切换 permission mode 到 `plan`
  - 引导“只探索/规划，不做实施改动”
- 关键位置：
  - `call` 在 `restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:76`

### 3.2 退出 Plan Mode
- 文件：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`
- 核心：
  - 从计划文件读取计划
  - 走用户审批语义
  - 退出计划状态并进入实现阶段
- 关键位置：
  - 校验当前确实在 plan mode：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:194`
  - 读取计划文件：`restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:245`

### 3.3 plans.ts：计划文件生命周期
- `restored-src/src/utils/plans.ts`
- 关键能力：
  - slug 生成/缓存：`getPlanSlug` `:32`
  - plans 目录解析：`getPlansDirectory` `:79`
  - 计划文件路径：`getPlanFilePath` `:119`
  - 读取计划：`getPlan` `:135`
  - resume/fork 恢复：`copyPlanForResume` `:164`，`copyPlanForFork` `:239`
  - 远端会话快照：`persistFileSnapshotIfRemote` `:360`

## 4. Task 机制（任务上下文）

### 4.1 任务存储与并发
- 文件：`restored-src/src/utils/tasks.ts`
- 特点：
  - 任务落盘到 `~/.claude/tasks/...`
  - 有 lock 机制防并发竞争
  - 状态：pending / in_progress / completed
- 关键入口：
  - `createTask` `:284`
  - `updateTask` `:370`
  - `listTasks` `:443`

### 4.2 运行时任务框架
- 文件：`restored-src/src/utils/task/framework.ts`
- 负责：
  - 注册/更新任务状态
  - 轮询任务输出
  - terminal task 清理
- 关键入口：
  - `registerTask` `:76`
  - `generateTaskAttachments` `:157`
  - `pollTasks` `:254`

## 5. 会话状态与上下文信号（sessionState）

- 文件：`restored-src/src/utils/sessionState.ts`
- 作用：
  - 维护 `idle/running/requires_action`
  - 承载 pending_action 元数据
  - permission mode 改变时对外通知
- 关键位置：
  - `notifySessionStateChanged` `:91`
  - `notifyPermissionModeChanged` `:147`

## 6. 关键设计结论

1) 上下文不是单一对象，而是“Prompt + Plan + Task + Session State”组合
2) Plan Mode 与权限模式深度耦合（通过 permission context 切换）
3) 任务系统负责把长过程拆成可跟踪对象，降低会话不可见性
4) 对远程/恢复场景有专门补偿逻辑（plan snapshot、session metadata）

## 7. 推荐阅读顺序

1) `restored-src/src/utils/queryContext.ts`
2) `restored-src/src/tools/EnterPlanModeTool/EnterPlanModeTool.ts`
3) `restored-src/src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`
4) `restored-src/src/utils/plans.ts`
5) `restored-src/src/utils/tasks.ts`
6) `restored-src/src/utils/task/framework.ts`
7) `restored-src/src/utils/sessionState.ts`

---
如果你愿意，我可以再给你补一版“Plan 模式状态机图（进入/审批/退出/失败回滚）”。