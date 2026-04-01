# ClaudeCode 子专题 06：文件系统权限与路径安全（filesystem.ts）

## 核心结论

`restored-src/src/utils/permissions/filesystem.ts` 是 Read/Edit/Write/Glob/Grep 等文件相关工具的安全边界核心。

## 1) 核心职责

1. 路径标准化与比较
2. 敏感目录/文件保护
3. 规则匹配（allow/deny/ask）
4. 建议规则生成（更窄权限）

## 2) 路径安全关键点

### 2.1 大小写归一
- `normalizeCaseForComparison` `restored-src/src/utils/permissions/filesystem.ts:89`
- 防止大小写混淆绕过（尤其 macOS/Windows）

### 2.2 设置文件识别
- `isClaudeSettingsPath` `:199`
- 对 `.claude/settings*.json` 做严格识别

### 2.3 Claude 配置目录保护
- `isClaudeConfigFilePath` `:224`
- 覆盖 `.claude/commands`、`.claude/agents`、`.claude/skills`

### 2.4 计划文件与会话记忆目录识别
- `isSessionPlanFile` `:244`
- `getSessionMemoryDir/getSessionMemoryPath` `:260` / `:268`

## 3) 危险目标集合

- 危险文件：`DANGEROUS_FILES` `:56`
- 危险目录：`DANGEROUS_DIRECTORIES` `:73`

这些目标通常触发更严格审批策略，避免自动编辑高风险配置。

## 4) 与权限规则系统关系

`filesystem.ts` 负责文件语义与路径语义；
`permissions.ts` 负责全局决策编排。

两者结合后形成：
- 规则层可配置
- 路径层可防绕过
- 模式层可动态控制

## 5) 设计价值

1. 防路径混淆/路径穿越导致的误授权
2. 对关键配置文件保持高警惕
3. 让文件工具在“可用性”与“安全性”之间有可解释的中间层

## 6) 建议联读

- `restored-src/src/tools/FileReadTool/FileReadTool.ts`
- `restored-src/src/tools/FileEditTool/FileEditTool.ts`
- `restored-src/src/utils/permissions/permissions.ts`

## 第三级补充：时序图（文本版）

文件类工具请求
-> 绝对路径展开与规范化
-> 路径安全检查（大小写、穿越、敏感目录）
-> 规则匹配（allow/ask/deny）
-> 生成权限结果与建议规则
-> 回到工具层执行或审批

关键状态点：
- 危险文件集合：`restored-src/src/utils/permissions/filesystem.ts:56`
- 危险目录集合：`restored-src/src/utils/permissions/filesystem.ts:73`
- 设置文件识别：`restored-src/src/utils/permissions/filesystem.ts:199`

## 第三级补充：关键函数索引表

| 函数/常量 | 作用 | 定位 |
|---|---|---|
| `normalizeCaseForComparison` | 统一大小写比较，防绕过 | `restored-src/src/utils/permissions/filesystem.ts:89` |
| `isClaudeSettingsPath` | 识别 Claude settings 文件 | `restored-src/src/utils/permissions/filesystem.ts:199` |
| `isClaudeConfigFilePath` | 识别 .claude 配置路径 | `restored-src/src/utils/permissions/filesystem.ts:224` |
| `isSessionPlanFile` | 识别当前会话计划文件 | `restored-src/src/utils/permissions/filesystem.ts:244` |
| `getSessionMemoryDir` | 获取会话记忆目录路径 | `restored-src/src/utils/permissions/filesystem.ts:260` |
| `getSessionMemoryPath` | 获取会话记忆文件路径 | `restored-src/src/utils/permissions/filesystem.ts:268` |
| `DANGEROUS_FILES` | 高风险文件集合 | `restored-src/src/utils/permissions/filesystem.ts:56` |
| `DANGEROUS_DIRECTORIES` | 高风险目录集合 | `restored-src/src/utils/permissions/filesystem.ts:73` |
