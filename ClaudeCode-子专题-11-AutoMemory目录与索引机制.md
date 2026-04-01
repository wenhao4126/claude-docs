# ClaudeCode 子专题 11：Auto Memory 目录与索引机制（memdir/paths）

## 核心结论

auto memory 是“长期协作记忆”的文件化机制，核心包括：
- 路径与开关决策（paths.ts）
- prompt 与索引处理（memdir.ts）

## 1) 开关与目录解析（paths.ts）

文件：`restored-src/src/memdir/paths.ts`

关键点：
- auto memory 是否启用：`isAutoMemoryEnabled` `:29`
- memory 基目录：`getMemoryBaseDir` `:84`
- 覆盖路径安全校验：`validateMemoryPath` `:108`

该校验会拦截高风险路径（如 root、UNC、非法值），避免记忆目录越界。

## 2) MEMORY.md 索引约束（memdir.ts）

文件：`restored-src/src/memdir/memdir.ts`

关键约束：
- 行数上限：`MAX_ENTRYPOINT_LINES = 200` `:35`
- 字节上限：`MAX_ENTRYPOINT_BYTES = 25000` `:38`
- 截断逻辑：`truncateEntrypointContent` `:57`

目的是控制上下文污染与 token 膨胀。

## 3) prompt 构建链

- `buildMemoryLines`：生成记忆行为规范
- `buildMemoryPrompt`：注入 MEMORY.md 内容
- `loadMemoryPrompt`：统一入口（含 team/kairos 分支）

## 4) 目录存在性保障

- `ensureMemoryDirExists` `:129`
- 框架确保目录可写，减少模型先探测目录的额外动作

## 5) 设计价值

1. 把“长期记忆”显式文件化
2. 用索引+主题文件结构避免单文件失控
3. 通过上限策略保持提示词可控
4. 支持个人/团队/远程场景扩展

## 6) 建议联读

- `restored-src/src/utils/memoryFileDetection.ts`
- `restored-src/src/utils/claudemd.ts`
- `restored-src/src/memdir/memoryTypes.ts`

## 第三级补充：时序图（文本版）

会话启动
-> `isAutoMemoryEnabled` 判定是否启用 auto memory
-> `getMemoryBaseDir/getAutoMemPath` 计算记忆目录
-> `ensureMemoryDirExists` 确保目录可写
-> `loadMemoryPrompt` 构建记忆提示段
-> `buildMemoryLines/buildMemoryPrompt` 注入 MEMORY.md 索引内容
-> 运行中按规则更新记忆文件与索引

关键状态点：
- auto memory 开关：`restored-src/src/memdir/paths.ts:29`
- memory base：`restored-src/src/memdir/paths.ts:84`
- 路径校验：`restored-src/src/memdir/paths.ts:108`
- 索引截断：`restored-src/src/memdir/memdir.ts:57`

## 第三级补充：关键函数索引表

| 函数/常量 | 作用 | 定位 |
|---|---|---|
| `isAutoMemoryEnabled` | auto memory 总开关判定 | `restored-src/src/memdir/paths.ts:29` |
| `getMemoryBaseDir` | 记忆基目录解析 | `restored-src/src/memdir/paths.ts:84` |
| `validateMemoryPath` | 记忆目录路径安全校验 | `restored-src/src/memdir/paths.ts:108` |
| `MAX_ENTRYPOINT_LINES` | MEMORY.md 行数上限 | `restored-src/src/memdir/memdir.ts:35` |
| `MAX_ENTRYPOINT_BYTES` | MEMORY.md 字节上限 | `restored-src/src/memdir/memdir.ts:38` |
| `truncateEntrypointContent` | 索引截断逻辑 | `restored-src/src/memdir/memdir.ts:57` |
| `ensureMemoryDirExists` | 确保 memory 目录存在 | `restored-src/src/memdir/memdir.ts:129` |
| `buildMemoryLines` | 生成记忆规则提示文本 | `restored-src/src/memdir/memdir.ts:199` |
| `buildMemoryPrompt` | 生成带索引内容的记忆提示 | `restored-src/src/memdir/memdir.ts:272` |
| `loadMemoryPrompt` | memory prompt 加载入口 | `restored-src/src/memdir/memdir.ts:419` |
