# ClaudeCode 子专题 10：Transcript 存储与恢复（sessionStorage.ts）

## 核心结论

`sessionStorage.ts` 是会话可恢复性的核心：
- 负责 transcript 路径、读写、恢复、子代理分流、远程元数据协作。

## 1) 路径体系

关键函数：
- `getTranscriptPath`：`restored-src/src/utils/sessionStorage.ts:202`
- `getTranscriptPathForSession`：`:207`
- `getAgentTranscriptPath`：`:247`

这三者保证主会话和子代理日志可区分。

## 2) 元数据侧车

- 子代理元数据写入：`writeAgentMetadata` `:283`
- 子代理元数据读取：`readAgentMetadata` `:292`
- 远程 agent 也有独立 metadata 文件

## 3) transcript 语义边界

- `isTranscriptMessage` 明确哪些类型算 transcript `:138`
- progress 属于 UI 临时态，不应进入链式 parentUuid

这能减少 resume 时链路污染。

## 4) 读写与恢复

- 写入：`recordTranscript`（同文件内）
- 读取：`loadTranscriptFile`（同文件内）
- 会处理历史兼容、链路桥接、恢复场景

## 5) 远程事件桥

- `setInternalEventWriter` `:501`
- 用于 CCR v2 internal event 持久化适配

## 6) 设计价值

1. 会话可恢复
2. 子代理可追踪
3. 远程场景可对齐
4. 兼容旧格式并控制 transcript 膨胀风险

## 7) 建议联读

- `restored-src/src/utils/sessionStoragePortable.ts`
- `restored-src/src/utils/sessionRestore.ts`
- `restored-src/src/utils/plans.ts`

## 第三级补充：时序图（文本版）

会话进行中
-> `recordTranscript` 追加消息到 jsonl
-> 子代理消息按 `getAgentTranscriptPath` 分流
-> 需要恢复时 `loadTranscriptFile` 回读并重建消息链
-> 读取 sidecar metadata（agent/remote）恢复执行上下文
-> 恢复后继续写入当前 transcript

关键状态点：
- 主 transcript 路径：`restored-src/src/utils/sessionStorage.ts:202`
- 子代理路径：`restored-src/src/utils/sessionStorage.ts:247`
- 写 agent metadata：`restored-src/src/utils/sessionStorage.ts:283`
- 设置 internal event writer：`restored-src/src/utils/sessionStorage.ts:501`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `getTranscriptPath` | 当前会话 transcript 路径 | `restored-src/src/utils/sessionStorage.ts:202` |
| `getTranscriptPathForSession` | 指定会话 transcript 路径 | `restored-src/src/utils/sessionStorage.ts:207` |
| `getAgentTranscriptPath` | 子代理 transcript 路径 | `restored-src/src/utils/sessionStorage.ts:247` |
| `writeAgentMetadata` | 持久化子代理元数据 | `restored-src/src/utils/sessionStorage.ts:283` |
| `readAgentMetadata` | 读取子代理元数据 | `restored-src/src/utils/sessionStorage.ts:292` |
| `sessionIdExists` | 判断会话文件是否存在 | `restored-src/src/utils/sessionStorage.ts:401` |
| `setInternalEventWriter` | 注册 CCR v2 写入器 | `restored-src/src/utils/sessionStorage.ts:501` |
| `recordTranscript` | transcript 追加写入入口 | `restored-src/src/utils/sessionStorage.ts:1408` |
| `loadTranscriptFile` | transcript 读取恢复入口 | `restored-src/src/utils/sessionStorage.ts:3472` |
