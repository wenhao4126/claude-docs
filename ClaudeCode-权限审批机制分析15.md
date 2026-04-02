# Claude Code 权限审批机制分析（claude-code-sourcemap）

## 1. 总览

权限系统核心目标：
- 在工具执行前做统一决策（allow / ask / deny）
- 支持规则化（allow/deny/ask 规则）+ 模式化（default/plan/auto/...）
- 对高风险路径做“不可绕过”保护（如 safetyCheck）

核心入口：
- `restored-src/src/utils/permissions/permissions.ts:473` `hasPermissionsToUseTool`
- 内核判断：`restored-src/src/utils/permissions/permissions.ts:1158` `hasPermissionsToUseToolInner`

## 2. 决策顺序（最关键）

按源码可归纳为以下顺序：

1) 全工具 deny 规则
- `getDenyRuleForTool(...)`
- `restored-src/src/utils/permissions/permissions.ts:1171`

2) 全工具 ask 规则
- `getAskRuleForTool(...)`
- `restored-src/src/utils/permissions/permissions.ts:1184`

3) 调用工具自身 `checkPermissions`
- `restored-src/src/utils/permissions/permissions.ts:1215`
- 各工具会返回更细粒度决策（例如 Bash 子命令级）

4) 强保护分支（即使 bypass 也要拦）
- `safetyCheck` 必须 ask
- `restored-src/src/utils/permissions/permissions.ts:1252`

5) 模式层（mode）
- 例如 bypassPermissions / plan + bypass 可用
- `restored-src/src/utils/permissions/permissions.ts:1262`

6) 全工具 allow 规则
- `toolAlwaysAllowedRule(...)`
- `restored-src/src/utils/permissions/permissions.ts:1284`

7) 若仍是 passthrough -> ask
- 统一生成权限请求文案
- `restored-src/src/utils/permissions/permissions.ts:1300`

## 3. auto mode 与分类器（classifier）

在 `hasPermissionsToUseTool` 外层还叠加了 auto mode 逻辑：

- 入口：`restored-src/src/utils/permissions/permissions.ts:520`
- 会尝试：
  1) 某些 fast-path（如 acceptEdits 语义允许）
  2) allowlist 工具直接放行
  3) 否则走分类器 `classifyYoloAction(...)`
     - `restored-src/src/utils/permissions/permissions.ts:693`

这个设计本质是：
- 尽量减少无意义弹窗
- 但把高风险动作继续收口在 classifier / ask 阶段

## 4. 规则体系

### 4.1 规则来源
- `PERMISSION_RULE_SOURCES`：settings + cliArg + command + session
- `restored-src/src/utils/permissions/permissions.ts:108`

### 4.2 三种规则
- allow 规则：`getAllowRules` `restored-src/src/utils/permissions/permissions.ts:121`
- deny 规则：`getDenyRules` `restored-src/src/utils/permissions/permissions.ts:212`
- ask 规则：`getAskRules` `restored-src/src/utils/permissions/permissions.ts:222`

### 4.3 Agent 规则
- 可针对 agent type 做 deny
- `restored-src/src/utils/permissions/permissions.ts:308`

## 5. 工具专属权限层

### 5.1 Bash 权限
- 入口：`restored-src/src/tools/BashTool/BashTool.tsx:539`
- 实际判定：`restored-src/src/tools/BashTool/bashPermissions.ts`
- Bash 层有自己的命令解析、前缀规则、复合命令拆解、classifier 协作

### 5.2 文件系统权限
- Read/Edit/Write 等依赖 `filesystem.ts`
- `restored-src/src/utils/permissions/filesystem.ts`
- 重点是路径安全、敏感目录、配置文件保护（.claude/.git/.vscode 等）

## 6. permissionSetup：模式切换安全策略

- 文件：`restored-src/src/utils/permissions/permissionSetup.ts`
- 作用：
  1) 初始化权限上下文
  2) 处理模式切换（plan/auto 等）
  3) 在进入 auto mode 等场景剥离危险规则（防止“规则过宽”绕过安全策略）

## 7. 关键安全设计

1) 双层权限：
- 全局规则层（permissions.ts）
- 工具细节层（bashPermissions/filesystem）

2) 不可绕过保护：
- `safetyCheck` 分支优先并强制 ask

3) 规则与模式分离：
- 规则负责静态策略
- mode 负责会话行为策略

4) Headless/异步代理处理：
- 无法弹窗时可先跑 hooks，再 fallback auto-deny
- 见 `runPermissionRequestHooksForHeadlessAgent` `restored-src/src/utils/permissions/permissions.ts:400`

## 8. 推荐阅读顺序

1) `restored-src/src/utils/permissions/permissions.ts`
2) `restored-src/src/utils/permissions/permissionSetup.ts`
3) `restored-src/src/tools/BashTool/bashPermissions.ts`
4) `restored-src/src/utils/permissions/filesystem.ts`

---
如果你要继续深挖，我可以下一篇补“权限决策表（按工具类型）”：Read/Edit/Write/Bash/Agent 分别在什么条件下是 allow、ask、deny。