# ClaudeCode 子专题 04：全局权限决策流程（permissions.ts）

## 核心结论

`restored-src/src/utils/permissions/permissions.ts` 是权限总裁决器。
最终目标：把每次工具调用归类成 `allow / ask / deny`。

## 1) 两层入口

1. 外层：`hasPermissionsToUseTool`  
- `restored-src/src/utils/permissions/permissions.ts:473`
- 负责最终决策包装，叠加 auto mode/classifier 逻辑

2. 内层：`hasPermissionsToUseToolInner`  
- `restored-src/src/utils/permissions/permissions.ts:1158`
- 负责基础权限顺序判定

## 2) 内层判定顺序（关键）

按代码顺序：

1. 工具级 deny（直接 deny）  
- `:1171`

2. 工具级 ask（通常 ask，部分 Bash 沙箱例外）  
- `:1184`

3. 调用工具自身 `checkPermissions`  
- `:1215`

4. 工具自身 deny 直接生效  
- `:1225`

5. 强保护（safetyCheck）优先 ask，不可被绕过  
- `:1252`

6. 模式分支（bypass/plan+bypass）  
- `:1262`

7. 工具级 allow  
- `toolAlwaysAllowedRule` `:1284`

8. passthrough 统一转 ask  
- `:1300`

## 3) 外层 auto mode 与 classifier

当模式是 auto（含 plan+auto active）时：
- 会尝试 fast-path（acceptEdits / allowlist）
- 否则进入分类器 `classifyYoloAction(...)`
- 见 `restored-src/src/utils/permissions/permissions.ts:693`

这层是“交互成本与安全”折中：
- 减少无意义审批
- 高风险动作仍需 classifier/ask

## 4) 规则来源与解析

- 规则来源常量：`PERMISSION_RULE_SOURCES` `:108`
- allow/deny/ask 规则构造：`:121` / `:212` / `:222`
- Agent deny 规则：`getDenyRuleForAgent` `:308`

## 5) Headless/异步代理兜底

- `runPermissionRequestHooksForHeadlessAgent` `:400`
- 无法弹窗时先走 hooks，仍无结果则走 auto-deny 路径

## 6) 设计要点

1. 先规则，后工具细节，再模式，再 classifier
2. safetyCheck 是硬边界
3. 规则层与工具层分离，职责清晰
4. 同时支持交互会话与无 UI 异步执行场景

## 7) 建议联读

- `restored-src/src/utils/permissions/permissionSetup.ts`
- `restored-src/src/tools/BashTool/bashPermissions.ts`
- `restored-src/src/utils/permissions/filesystem.ts`

## 第三级补充：时序图（文本版）

工具调用发生
-> `hasPermissionsToUseTool` 外层接管
-> `hasPermissionsToUseToolInner` 进入基础决策
-> deny/ask/tool.checkPermissions/safetyCheck/mode/allow 依次判定
-> 若 auto mode：走 fast-path 或 `classifyYoloAction`
-> 输出最终 `allow/ask/deny`
-> 交由工具执行或触发审批提示

关键状态点：
- 外层入口：`restored-src/src/utils/permissions/permissions.ts:473`
- 内层入口：`restored-src/src/utils/permissions/permissions.ts:1158`
- classifier 调用：`restored-src/src/utils/permissions/permissions.ts:693`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `hasPermissionsToUseTool` | 权限决策总入口（含 auto mode） | `restored-src/src/utils/permissions/permissions.ts:473` |
| `hasPermissionsToUseToolInner` | 基础权限顺序判定 | `restored-src/src/utils/permissions/permissions.ts:1158` |
| `createPermissionRequestMessage` | 生成审批提示文案 | `restored-src/src/utils/permissions/permissions.ts:137` |
| `getDenyRuleForTool` | 工具级 deny 规则匹配 | `restored-src/src/utils/permissions/permissions.ts:287` |
| `getAskRuleForTool` | 工具级 ask 规则匹配 | `restored-src/src/utils/permissions/permissions.ts:297` |
| `toolAlwaysAllowedRule` | 工具级 allow 规则匹配 | `restored-src/src/utils/permissions/permissions.ts:275` |
| `classifyYoloAction`（调用点） | auto mode 分类器判定 | `restored-src/src/utils/permissions/permissions.ts:693` |
| `runPermissionRequestHooksForHeadlessAgent` | 无 UI 场景权限 hook 兜底 | `restored-src/src/utils/permissions/permissions.ts:400` |
