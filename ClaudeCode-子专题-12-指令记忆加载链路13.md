# ClaudeCode 子专题 12：指令记忆加载链路（claudemd + memoryFileDetection）

## 核心结论

系统提示中的“规则/记忆文件”不是单一路径读取，而是多层来源合并，并带 include 机制。

## 1) 加载优先级

见 `restored-src/src/utils/claudemd.ts:1` 顶部注释：

低优先到高优先大致为：
1. managed memory
2. user memory（`~/.claude/CLAUDE.md`）
3. project memory（`CLAUDE.md` / `.claude/rules/*.md`）
4. local memory（`CLAUDE.local.md`）

靠近当前目录、后加载内容优先级更高。

## 2) @include 机制

同文件注释说明支持：
- `@path` / `@./` / `@~/` / `@/absolute`

并有保护：
- 只处理文本类扩展
- 防循环 include
- 不存在文件静默忽略

## 3) 与 auto memory 的关联

`claudemd.ts` 还会读取 auto memory 的入口文件（MEMORY.md），并经过截断策略处理。

## 4) memoryFileDetection 的作用

文件：`restored-src/src/utils/memoryFileDetection.ts`

关键能力：
- `detectSessionFileType`：识别 session_memory/session_transcript `:40`
- `isAutoManagedMemoryFile`：识别自动托管记忆文件 `:133`
- `isMemoryDirectory`：识别记忆相关目录 `:152`
- `isShellCommandTargetingMemory`：判断 shell 命令是否触达记忆路径 `:215`

## 5) 为什么要这层识别

因为系统在多处要做差异化处理：
- UI 折叠/展示策略
- 权限策略提示
- 统计与诊断

没有统一识别层会导致行为不一致。

## 6) 设计价值

1. 指令来源可追踪、可叠加
2. include 提升模块化复用
3. 记忆文件有统一识别语义，减少分支漂移
4. 兼顾灵活性与可控性

## 7) 建议联读

- `restored-src/src/memdir/memdir.ts`
- `restored-src/src/memdir/paths.ts`
- `restored-src/src/utils/permissions/filesystem.ts`

## 第三级补充：时序图（文本版）

系统提示构建阶段
-> `claudemd` 按优先级发现并加载 CLAUDE*.md / rules
-> 解析 frontmatter 与 `@include` 引用
-> 读取 auto memory 入口（MEMORY.md）并按上限截断
-> 合并成最终 instructions block
-> `memoryFileDetection` 在工具读写时识别记忆相关路径
-> UI/权限/统计按记忆类型走分支处理

关键状态点：
- 指令加载说明：`restored-src/src/utils/claudemd.ts:1`
- memory instruction prompt 常量：`restored-src/src/utils/claudemd.ts:88`
- session file type 检测：`restored-src/src/utils/memoryFileDetection.ts:40`

## 第三级补充：关键函数索引表

| 函数/常量 | 作用 | 定位 |
|---|---|---|
| `MEMORY_INSTRUCTION_PROMPT` | 指令加载提示文本常量 | `restored-src/src/utils/claudemd.ts:88` |
| `detectSessionFileType` | 识别 session_memory/session_transcript | `restored-src/src/utils/memoryFileDetection.ts:40` |
| `detectSessionPatternType` | 基于 pattern 识别会话记忆目标 | `restored-src/src/utils/memoryFileDetection.ts:65` |
| `isAutoMemFile` | 判断是否 auto memory 文件 | `restored-src/src/utils/memoryFileDetection.ts:87` |
| `memoryScopeForPath` | 判定 personal/team memory scope | `restored-src/src/utils/memoryFileDetection.ts:106` |
| `isAutoManagedMemoryFile` | 判定自动托管记忆文件 | `restored-src/src/utils/memoryFileDetection.ts:133` |
| `isMemoryDirectory` | 判定是否记忆相关目录 | `restored-src/src/utils/memoryFileDetection.ts:152` |
| `isShellCommandTargetingMemory` | shell 命令记忆路径触达识别 | `restored-src/src/utils/memoryFileDetection.ts:215` |
| `isAutoManagedMemoryPattern` | pattern 是否命中记忆文件 | `restored-src/src/utils/memoryFileDetection.ts:277` |
