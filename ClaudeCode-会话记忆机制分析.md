# Claude Code 会话记忆机制分析（claude-code-sourcemap）

## 1. 两类“记忆”要区分

在这个项目中，“记忆”实际上有两条线：

1) 会话存储（session transcript）
- 记录对话与系统事件，便于恢复
- 主要在 `sessionStorage.ts`

2) 文件化记忆（auto memory / MEMORY.md）
- 面向长期偏好与协作背景
- 主要在 `memdir/*` + `memoryFileDetection.ts` + `claudemd.ts`

## 2. 会话存储（Session Storage）

核心文件：`restored-src/src/utils/sessionStorage.ts`

### 2.1 transcript 路径
- 当前会话 transcript 路径：`getTranscriptPath` `:202`
- 指定 session 路径：`getTranscriptPathForSession` `:207`

### 2.2 subagent transcript
- 子代理 transcript 路径：`getAgentTranscriptPath` `:247`
- 这让主线程/子代理记录可分离

### 2.3 元数据侧车
- 子代理元数据：
  - `writeAgentMetadata` `:283`
  - `readAgentMetadata` `:292`
- 远程 agent 元数据也有独立 sidecar（remote-agent-*.meta.json）

### 2.4 transcript 读写
- 记录写入：`recordTranscript`（同文件内）
- 加载恢复：`loadTranscriptFile`（同文件内）
- 还有 v2 internal event writer/reader 对远端会话做适配：
  - `setInternalEventWriter` `:501`

## 3. memoryFileDetection：识别“记忆相关文件”

核心文件：`restored-src/src/utils/memoryFileDetection.ts`

### 3.1 会话记忆/转录识别
- `detectSessionFileType(...)` 返回：
  - `session_memory`
  - `session_transcript`
- 见 `restored-src/src/utils/memoryFileDetection.ts:40`

### 3.2 自动记忆目录识别
- `isAutoMemFile` / `memoryScopeForPath`
- 支持 personal/team scope 判定

### 3.3 shell 命令目标检测
- `isShellCommandTargetingMemory(command)`
- 用于判断 Bash/PowerShell 操作是否在触达记忆目录

## 4. memdir：auto memory 指令与索引机制

核心文件：`restored-src/src/memdir/memdir.ts`

### 4.1 MEMORY.md 截断策略
- `MAX_ENTRYPOINT_LINES = 200`
- `MAX_ENTRYPOINT_BYTES = 25000`
- `truncateEntrypointContent(...)` 防止 MEMORY.md 过长
- 见 `restored-src/src/memdir/memdir.ts:35`、`:57`

### 4.2 内存目录存在性保证
- `ensureMemoryDirExists(...)`
- 目的是让模型“可直接写”而不是先 mkdir
- `restored-src/src/memdir/memdir.ts:129`

### 4.3 构建 memory prompt
- `buildMemoryLines(...)` 生成记忆行为规范文本
- `buildMemoryPrompt(...)` 注入 MEMORY.md 内容
- `loadMemoryPrompt(...)` 统一入口（含 TEAMMEM/KAIROS 分支）

## 5. memdir/paths：记忆目录路径解析

核心文件：`restored-src/src/memdir/paths.ts`

### 5.1 auto memory 开关
- `isAutoMemoryEnabled()`：综合 env/settings/remote/simple 模式
- 见 `restored-src/src/memdir/paths.ts:29`

### 5.2 记忆基目录
- `getMemoryBaseDir()`：remote override 或 `~/.claude`
- 见 `restored-src/src/memdir/paths.ts:84`

### 5.3 自定义 auto memory path
- 支持 env override 与 settings override
- 并带路径安全校验（绝对路径、UNC、null byte 等）
- 见 `validateMemoryPath(...)` `restored-src/src/memdir/paths.ts:108`

## 6. claudemd：指令记忆加载顺序

核心文件：`restored-src/src/utils/claudemd.ts`

头部注释给出了加载优先级（低 -> 高）：
1) managed memory
2) user memory（`~/.claude/CLAUDE.md`）
3) project memory（`CLAUDE.md` / `.claude/rules/*.md`）
4) local memory（`CLAUDE.local.md`）

并支持 `@include` 语法扩展指令文件。
见 `restored-src/src/utils/claudemd.ts:1`

## 7. 这套“会话记忆”设计的特点

1) 对话记录与长期偏好分层
- transcript 解决恢复
- memory files 解决长期协作风格

2) 记忆文件有显式边界
- 通过路径检测、scope、长度限制控制风险与上下文膨胀

3) 远程场景有补偿
- sidecar metadata + snapshot 机制支撑 resume

4) 指令系统与记忆系统联动
- claudemd 把多来源规则归并进系统提示

## 8. 推荐阅读顺序

1) `restored-src/src/utils/sessionStorage.ts`
2) `restored-src/src/utils/memoryFileDetection.ts`
3) `restored-src/src/memdir/paths.ts`
4) `restored-src/src/memdir/memdir.ts`
5) `restored-src/src/utils/claudemd.ts`

---
如果你要继续，我可以补一篇“sessionStorage 恢复流程深挖”，专门拆 `record/load/resume/fork/subagent` 的状态迁移。