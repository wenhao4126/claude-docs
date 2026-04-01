# ClaudeCode 子专题 07：Prompt 上下文拼装（queryContext.ts）

## 核心结论

`restored-src/src/utils/queryContext.ts` 负责把 query 所需上下文拼成可送模型的前缀基座。

## 1) 三段式上下文

入口：`fetchSystemPromptParts(...)`  
`restored-src/src/utils/queryContext.ts:44`

返回三段：
- `defaultSystemPrompt`
- `userContext`
- `systemContext`

## 2) customSystemPrompt 分支

当提供 `customSystemPrompt`：
- 跳过默认 `getSystemPrompt`
- 跳过 `getSystemContext`
- 逻辑见 `restored-src/src/utils/queryContext.ts:34`

这保证“完全替换”语义，而不是混合默认策略。

## 3) side question fallback

入口：`buildSideQuestionFallbackParams(...)`  
`restored-src/src/utils/queryContext.ts:88`

用途：
- 在某些恢复/分支场景下构建兜底上下文
- 维持 cache-safe 参数一致性，尽量命中缓存

## 4) 设计价值

1. 上下文拼装集中化，避免各处重复拼 prompt
2. 明确处理“默认提示词 vs 自定义提示词”关系
3. 为 side question/fork 等场景提供稳定 fallback

## 5) 建议联读

- `restored-src/src/constants/prompts.js`
- `restored-src/src/context.js`
- `restored-src/src/utils/systemPrompt.ts`

## 第三级补充：时序图（文本版）

收到 query 请求
-> `fetchSystemPromptParts` 并发拉取 system/user/systemContext
-> 若存在 customSystemPrompt：跳过默认 system 构建分支
-> 拼装 systemPrompt
-> 构造 toolUseContext 与消息上下文
-> 输出 CacheSafeParams 供 query/sideQuestion 使用

关键状态点：
- 主入口：`restored-src/src/utils/queryContext.ts:44`
- fallback 构建：`restored-src/src/utils/queryContext.ts:88`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `fetchSystemPromptParts` | 拉取三段式上下文片段 | `restored-src/src/utils/queryContext.ts:44` |
| `buildSideQuestionFallbackParams` | side question 兜底上下文构建 | `restored-src/src/utils/queryContext.ts:88` |
| `getSystemPrompt`（调用） | 构造默认系统提示词 | `restored-src/src/utils/queryContext.ts:64` |
| `getUserContext`（调用） | 获取用户上下文 | `restored-src/src/utils/queryContext.ts:70` |
| `getSystemContext`（调用） | 获取系统上下文 | `restored-src/src/utils/queryContext.ts:71` |
| `asSystemPrompt`（调用） | 组装最终 system prompt 结构 | `restored-src/src/utils/queryContext.ts:127` |
