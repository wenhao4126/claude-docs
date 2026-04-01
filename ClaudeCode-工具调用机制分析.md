# Claude Code 工具调用机制分析（claude-code-sourcemap）

## 1. 总览：工具调用主链路

这个项目里，“工具调用”是围绕统一 `Tool` 接口展开的。主流程可以概括为：

1) 定义统一工具协议与上下文
- `restored-src/src/Tool.ts:158` 定义 `ToolUseContext`
- `restored-src/src/Tool.ts:362` 定义 `Tool` 类型（`call/validateInput/checkPermissions/render...`）

2) 组装可用工具池
- `restored-src/src/tools.ts:193` `getAllBaseTools()` 汇总所有内置工具
- `restored-src/src/tools.ts:271` `getTools()` 按模式/权限过滤
- `restored-src/src/tools.ts:345` `assembleToolPool()` 合并 built-in + MCP 工具

3) 具体工具执行
- 例如 Bash：`restored-src/src/tools/BashTool/BashTool.tsx:420`
- 例如 Read：`restored-src/src/tools/FileReadTool/FileReadTool.ts`
- 例如 Edit：`restored-src/src/tools/FileEditTool/FileEditTool.ts:85`
- 例如 Agent：`restored-src/src/tools/AgentTool/AgentTool.tsx:195`

## 2. Tool 协议关键点

### 2.1 ToolUseContext（运行时环境）
- `ToolUseContext` 包含：
  - 当前工具集、命令集、模型、thinking 配置
  - `getAppState/setAppState`
  - 消息链 `messages`
  - 读文件缓存 `readFileState`
  - 权限相关上下文（由 AppState 持有）
- 见 `restored-src/src/Tool.ts:158`

### 2.2 Tool 方法分层
核心分层（从“能不能执行”到“如何展示”）：
- 输入校验：`validateInput`（可选）`restored-src/src/Tool.ts:489`
- 权限决策：`checkPermissions`（必经）`restored-src/src/Tool.ts:500`
- 实际执行：`call` `restored-src/src/Tool.ts:379`
- 呈现输出：`renderToolUseMessage/renderToolResultMessage` 一系列 UI 渲染方法

### 2.3 默认行为与 buildTool
- `buildTool` 给工具补默认实现，避免每个工具重复样板代码
- 见 `restored-src/src/Tool.ts:757`、`restored-src/src/Tool.ts:783`

## 3. tools.ts：工具池组装与过滤

### 3.1 getAllBaseTools
- 统一列出工具（Agent、Bash、Read、Edit、Write、Task、Plan、Skill 等）
- 见 `restored-src/src/tools.ts:193`
- 同时受 feature gate / 环境变量控制（某些工具按需启用）

### 3.2 getTools
- 会先按权限 deny 规则做过滤：`filterToolsByDenyRules`（`restored-src/src/tools.ts:262`）
- 再按模式（如 SIMPLE、REPL）进一步裁剪
- 见 `restored-src/src/tools.ts:271`

### 3.3 assembleToolPool
- 把 built-in 与 MCP tools 合并
- 名称排序 + 去重，稳定提示缓存
- 见 `restored-src/src/tools.ts:345`

## 4. 典型工具执行路径

### 4.1 BashTool
- 定义：`restored-src/src/tools/BashTool/BashTool.tsx:420`
- 权限检查：`restored-src/src/tools/BashTool/BashTool.tsx:539` -> `bashToolHasPermission`
- 实际命令执行：`restored-src/src/tools/BashTool/BashTool.tsx:881` `exec(...)`
- 沙箱决策：`restored-src/src/tools/BashTool/BashTool.tsx:896` `shouldUseSandbox(...)`

### 4.2 FileReadTool
- 权限检查：`restored-src/src/tools/FileReadTool/FileReadTool.ts:398` -> `checkReadPermissionForTool`
- 输入校验：`restored-src/src/tools/FileReadTool/FileReadTool.ts:418`
- 读取实现：`restored-src/src/tools/FileReadTool/FileReadTool.ts:1022` `readFileInRange(...)`

### 4.3 FileEditTool
- 定义：`restored-src/src/tools/FileEditTool/FileEditTool.ts:85`
- 权限检查：`restored-src/src/tools/FileEditTool/FileEditTool.ts:125` -> `checkWritePermissionForTool`
- 输入校验：`restored-src/src/tools/FileEditTool/FileEditTool.ts:137`
- patch 计算：`restored-src/src/tools/FileEditTool/FileEditTool.ts:482` `getPatchForEdit(...)`

### 4.4 AgentTool
- 定义：`restored-src/src/tools/AgentTool/AgentTool.tsx:195`
- 工具池组装：`restored-src/src/tools/AgentTool/AgentTool.tsx:577` `assembleToolPool(...)`
- 启动执行：`restored-src/src/tools/AgentTool/AgentTool.tsx:736` / `846` / `925` `runAgent(...)`
- 元数据落盘：`restored-src/src/tools/AgentTool/AgentTool.tsx:673` `writeAgentMetadata(...)`

## 5. 工具调用中的几个设计特点

1) “统一协议 + 各工具特化”
- 公共框架在 `Tool.ts`
- 差异化逻辑在各工具内部（例如 Bash 有 AST/命令语义层）

2) 先过滤再执行
- 工具集合先过 deny 规则，减少模型可见能力面

3) 执行与展示分离
- `call` 负责行为，`render...` 负责 UI/转录表现

4) 可扩展
- MCP 工具与内置工具通过统一协议融合

## 6. 建议阅读顺序

1) `restored-src/src/Tool.ts`
2) `restored-src/src/tools.ts`
3) `restored-src/src/tools/BashTool/BashTool.tsx`
4) `restored-src/src/tools/FileReadTool/FileReadTool.ts`
5) `restored-src/src/tools/FileEditTool/FileEditTool.ts`
6) `restored-src/src/tools/AgentTool/AgentTool.tsx`

---
如果你需要，我下一步可以再给你补一版“工具调用时序图（文本版）”，把 `validateInput -> checkPermissions -> call -> render` 每一步输入输出写成可复用模板。