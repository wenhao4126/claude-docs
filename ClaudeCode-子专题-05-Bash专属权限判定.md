# ClaudeCode 子专题 05：Bash 专属权限判定（bashPermissions.ts）

## 核心结论

Bash 工具权限不是简单白名单判断，而是“命令结构化解析 + 规则匹配 + 安全语义检查 + 分类器协作”。

核心文件：`restored-src/src/tools/BashTool/bashPermissions.ts`

## 1) 入口关系

- BashTool 调用：`restored-src/src/tools/BashTool/BashTool.tsx:539`
- 进入 `bashToolHasPermission(...)`
- Bash 专层会返回细粒度 `PermissionResult`

## 2) 为什么要专层

Bash 命令有复合结构：
- `&& || | ;` 组合
- 前缀环境变量
- heredoc
- 子命令/重定向

如果只做字符串匹配，容易出现：
- 规则误匹配
- 安全绕过
- 建议规则不可复用

## 3) 关键机制

### 3.1 命令前缀提取
- `getSimpleCommandPrefix` `restored-src/src/tools/BashTool/bashPermissions.ts:160`
- 目标：从命令中提炼可复用规则（如 `git commit:*`）

### 3.2 危险前缀阻断
- `BARE_SHELL_PREFIXES` `:195`
- 防止建议出过宽规则（如 `bash:*`）

### 3.3 多子命令限制
- `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK` `:102`
- 复杂命令超过阈值时倾向 ask，避免解析成本/安全不确定性

### 3.4 分类器协作
- 导入 `classifyBashCommand` 等能力
- 能按 allow/ask/deny 描述做语义判断

## 4) 与全局权限层协作方式

- 全局层先做工具级规则与模式判断
- Bash 专层再做“命令内容级”判定
- 最终结果回到全局流程统一出 allow/ask/deny

## 5) 设计价值

1. 提升 Bash 权限判定准确性
2. 把“可自动化规则”与“必须审批场景”区分开
3. 对复杂 shell 语法保持保守安全策略

## 6) 建议联读

- `restored-src/src/tools/BashTool/BashTool.tsx`
- `restored-src/src/utils/permissions/permissions.ts`
- `restored-src/src/utils/bash/ast.ts`

## 第三级补充：时序图（文本版）

Bash 工具请求
-> `bashToolHasPermission` 进入 Bash 专层
-> 命令切分/解析（前缀、子命令、重定向、heredoc）
-> 规则匹配（allow/ask/deny）
-> 必要时进入 classifier 协作
-> 输出 `PermissionResult`
-> 返回全局权限层继续决策

关键状态点：
- 前缀提取：`restored-src/src/tools/BashTool/bashPermissions.ts:160`
- 危险前缀阻断：`restored-src/src/tools/BashTool/bashPermissions.ts:195`
- 子命令上限：`restored-src/src/tools/BashTool/bashPermissions.ts:102`

## 第三级补充：关键函数索引表

| 函数/常量 | 作用 | 定位 |
|---|---|---|
| `getSimpleCommandPrefix` | 提取可复用命令前缀规则 | `restored-src/src/tools/BashTool/bashPermissions.ts:160` |
| `getFirstWordPrefix` | UI/建议层首词前缀提取 | `restored-src/src/tools/BashTool/bashPermissions.ts:242` |
| `suggestionForExactCommand` | 生成命令授权建议规则 | `restored-src/src/tools/BashTool/bashPermissions.ts:265` |
| `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK` | 复杂命令安全检查上限 | `restored-src/src/tools/BashTool/bashPermissions.ts:102` |
| `BARE_SHELL_PREFIXES` | 禁止过宽前缀建议集合 | `restored-src/src/tools/BashTool/bashPermissions.ts:195` |
| `checkPermissionMode`（导入） | 模式层约束检查 | `restored-src/src/tools/BashTool/bashPermissions.ts:75` |
| `checkPathConstraints`（导入） | 路径约束检查 | `restored-src/src/tools/BashTool/bashPermissions.ts:76` |
| `checkSedConstraints`（导入） | sed 编辑约束检查 | `restored-src/src/tools/BashTool/bashPermissions.ts:77` |
