# ClaudeCode 子专题 09：Task 机制与会话状态

## 核心结论

Task 系统用于把长过程拆解成可追踪单元；
SessionState 系统用于向外部声明当前会话状态（idle/running/requires_action）。

## 1) Task 持久层（tasks.ts）

文件：`restored-src/src/utils/tasks.ts`

关键点：
- 状态枚举：pending/in_progress/completed（`:69`）
- 落盘目录：`~/.claude/tasks/...`
- 文件锁防并发竞争（LOCK_OPTIONS）
- 核心操作：
  - `createTask` `:284`
  - `updateTask` `:370`
  - `listTasks` `:443`
  - `claimTask` `:541`

## 2) Task 运行框架（framework.ts）

文件：`restored-src/src/utils/task/framework.ts`

核心职责：
- 注册任务：`registerTask` `:76`
- 轮询输出：`pollTasks` `:254`
- 管理附件与偏移：`generateTaskAttachments` `:157`
- 终态任务回收：`evictTerminalTask` `:124`

## 3) 会话状态（sessionState.ts）

文件：`restored-src/src/utils/sessionState.ts`

关键点：
- 会话态定义：`SessionState` `:0`
- 变更通知：`notifySessionStateChanged` `:91`
- permission mode 通知：`notifyPermissionModeChanged` `:147`
- 可附带 pending_action 细节，便于前端展示阻塞原因

## 4) Task 与 SessionState 的关系

- Task 负责“具体工作项”
- SessionState 负责“会话整体态势”

两者叠加后：
- 用户能看到当前是不是在跑任务
- 也能看到跑到了哪一步/卡在哪

## 5) 设计价值

1. 降低长流程黑箱感
2. 适配本地/远程/多代理任务
3. 提供可恢复、可通知、可追踪基础

## 6) 建议联读

- `restored-src/src/tasks/LocalAgentTask/*`
- `restored-src/src/tasks/RemoteAgentTask/*`
- `restored-src/src/utils/task/diskOutput.ts`

## 第三级补充：时序图（文本版）

任务创建请求
-> `createTask` 落盘生成任务
-> 任务进入 pending/in_progress
-> `registerTask` 注册到 AppState
-> `pollTasks` 轮询任务输出
-> `generateTaskAttachments` 生成状态/增量输出
-> 任务完成后进入 completed 并触发回收
-> `notifySessionStateChanged` 同步会话级状态

关键状态点：
- 任务创建：`restored-src/src/utils/tasks.ts:284`
- 任务更新：`restored-src/src/utils/tasks.ts:370`
- 任务轮询：`restored-src/src/utils/task/framework.ts:254`
- 会话状态通知：`restored-src/src/utils/sessionState.ts:91`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `createTask` | 创建并落盘新任务 | `restored-src/src/utils/tasks.ts:284` |
| `updateTask` | 更新任务状态/字段 | `restored-src/src/utils/tasks.ts:370` |
| `listTasks` | 列出任务列表 | `restored-src/src/utils/tasks.ts:443` |
| `claimTask` | 原子化领取任务 | `restored-src/src/utils/tasks.ts:541` |
| `registerTask` | 注册任务到 AppState | `restored-src/src/utils/task/framework.ts:76` |
| `generateTaskAttachments` | 生成任务增量附件 | `restored-src/src/utils/task/framework.ts:157` |
| `pollTasks` | 轮询运行中任务 | `restored-src/src/utils/task/framework.ts:254` |
| `notifySessionStateChanged` | 会话状态变更广播 | `restored-src/src/utils/sessionState.ts:91` |
| `notifyPermissionModeChanged` | 权限模式变化通知 | `restored-src/src/utils/sessionState.ts:147` |
