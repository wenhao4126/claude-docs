# ClaudeCode 子专题 01：工具协议与上下文（Tool.ts）

## 核心结论

`restored-src/src/Tool.ts` 是全工具系统的“协议层”。
它定义了：
- 工具统一接口（Tool）
- 工具运行上下文（ToolUseContext）
- 工具结果与进度结构（ToolResult / ToolProgress）

## 1) ToolUseContext 的作用

关键定义：`restored-src/src/Tool.ts:158`

它不是“单纯参数”，而是工具运行时的完整环境容器，包含：
- `options`（模型、工具集、命令集、MCP 等）
- `getAppState/setAppState`
- `messages`（当前消息链）
- `readFileState`（读取缓存）
- 通知、UI、任务、会话等钩子能力

这意味着任何工具都可以在统一上下文中：
- 读配置
- 改状态
- 发进度
- 参与会话级行为

## 2) Tool 接口分层

关键定义：`restored-src/src/Tool.ts:362`

核心方法按职责分层：
1. 输入层：`inputSchema`、`validateInput`（可选）
2. 权限层：`checkPermissions`（关键）
3. 执行层：`call`
4. 呈现层：`renderToolUseMessage`、`renderToolResultMessage` 等

这种设计把“能否做”与“怎么做”与“怎么展示”分开，便于扩展。

## 3) 默认行为：buildTool

关键位置：
- 默认值：`restored-src/src/Tool.ts:757`
- 构建函数：`restored-src/src/Tool.ts:783`

`buildTool` 的作用：
- 给工具补默认实现（如 `isEnabled/isReadOnly/checkPermissions`）
- 减少样板代码
- 让每个工具只专注其差异化逻辑

## 4) 协议层设计价值

1. 可组合：不同工具共享同一执行协议
2. 可治理：权限与状态在统一通道处理
3. 可观测：进度、消息、结果结构一致
4. 可演进：MCP / 内置工具都能挂在同一模型下

## 5) 建议联读

- `restored-src/src/tools.ts`（工具池组装）
- `restored-src/src/utils/permissions/permissions.ts`（权限决策主链）
- 任一具体工具（如 BashTool）观察如何实现协议

## 第三级补充：时序图（文本版）

用户请求工具调用
-> Tool 协议解析 inputSchema
-> 工具可选 validateInput
-> 权限层 checkPermissions（含全局权限系统）
-> 工具 call 执行
-> 生成 ToolResult
-> renderToolUse/ResultMessage 渲染
-> 消息写入会话链

关键状态点：
- 权限决策点：`restored-src/src/Tool.ts:500`
- 执行入口：`restored-src/src/Tool.ts:379`
- 结果结构：`restored-src/src/Tool.ts:321`

## 第三级补充：关键函数索引表

| 函数/类型 | 作用 | 定位 |
|---|---|---|
| `ToolUseContext` | 工具运行时上下文总容器 | `restored-src/src/Tool.ts:158` |
| `Tool` | 统一工具协议接口 | `restored-src/src/Tool.ts:362` |
| `buildTool` | 组装工具默认行为 | `restored-src/src/Tool.ts:783` |
| `findToolByName` | 按名称/别名查找工具 | `restored-src/src/Tool.ts:358` |
| `toolMatchesName` | 工具名/别名匹配 | `restored-src/src/Tool.ts:348` |
| `filterToolProgressMessages` | 过滤 hook 进度消息 | `restored-src/src/Tool.ts:312` |
