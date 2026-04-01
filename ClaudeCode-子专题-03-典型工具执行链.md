# ClaudeCode 子专题 03：典型工具执行链（Bash/Read/Edit/Agent）

## 核心结论

四类代表性工具展示了同一套路：
`validateInput -> checkPermissions -> call -> render`

---

## 1) BashTool

- 定义：`restored-src/src/tools/BashTool/BashTool.tsx:420`
- 权限：`restored-src/src/tools/BashTool/BashTool.tsx:539` -> `bashToolHasPermission`
- 执行：`restored-src/src/tools/BashTool/BashTool.tsx:881` `exec(...)`
- 沙箱：`restored-src/src/tools/BashTool/BashTool.tsx:896` `shouldUseSandbox(...)`

特点：
- 命令语义复杂，权限判断最重
- 兼顾后台任务、沙箱、输出持久化

## 2) FileReadTool

- 权限：`restored-src/src/tools/FileReadTool/FileReadTool.ts:398` `checkReadPermissionForTool`
- 校验：`restored-src/src/tools/FileReadTool/FileReadTool.ts:418`
- 读取：`restored-src/src/tools/FileReadTool/FileReadTool.ts:1022` `readFileInRange(...)`

特点：
- 强调绝对路径、大小/token 限制
- 对 PDF/图片/notebook 有专门分支

## 3) FileEditTool

- 定义：`restored-src/src/tools/FileEditTool/FileEditTool.ts:85`
- 权限：`restored-src/src/tools/FileEditTool/FileEditTool.ts:125` `checkWritePermissionForTool`
- 校验：`restored-src/src/tools/FileEditTool/FileEditTool.ts:137`
- patch：`restored-src/src/tools/FileEditTool/FileEditTool.ts:482` `getPatchForEdit(...)`

特点：
- 对文件存在性、内容匹配、大小、敏感路径都有约束
- 以精确替换为核心，不做隐式大改

## 4) AgentTool

- 定义：`restored-src/src/tools/AgentTool/AgentTool.tsx:195`
- 工具池：`restored-src/src/tools/AgentTool/AgentTool.tsx:577` `assembleToolPool(...)`
- 执行：`restored-src/src/tools/AgentTool/AgentTool.tsx:736` / `846` / `925` `runAgent(...)`
- 元数据：`restored-src/src/tools/AgentTool/AgentTool.tsx:673` `writeAgentMetadata(...)`

特点：
- 是“工具中的编排器”
- 把工具调用进一步委派给子代理

## 5) 共同模式总结

1. 协议统一（都走 Tool 接口）
2. 权限先行（先判断再执行）
3. 结果可渲染（UI 与模型结果分离）
4. 可观测（进度、任务、元数据可追踪）

## 6) 实战阅读建议

先读 Bash，再读 Read/Edit，最后读 Agent。
原因：
- Bash 覆盖权限/执行/输出大部分复杂场景
- Read/Edit 展示文件边界治理
- Agent 展示跨执行体编排能力

## 第三级补充：时序图（文本版）

### BashTool
请求 Bash
-> `validateInput`（如 sleep/后台限制）
-> `checkPermissions`（`bashToolHasPermission`）
-> `exec` 执行命令
-> 输出处理（截断/持久化/渲染）

### FileReadTool
请求 Read
-> `validateInput`（路径/分页/大小等）
-> `checkReadPermissionForTool`
-> `readFileInRange`/PDF/图片分支
-> 结果序列化与展示

### FileEditTool
请求 Edit
-> `validateInput`（old/new/文件一致性）
-> `checkWritePermissionForTool`
-> `getPatchForEdit`
-> 写入并返回 patch 结果

### AgentTool
请求 Agent
-> 构建 worker 工具池 `assembleToolPool`
-> 权限/模式检查
-> `runAgent` 启动子代理
-> 写 metadata + 任务结果回传

## 第三级补充：关键函数索引表

| 工具 | 关键函数 | 作用 | 定位 |
|---|---|---|---|
| Bash | `checkPermissions` | Bash 权限入口 | `restored-src/src/tools/BashTool/BashTool.tsx:539` |
| Bash | `exec` 调用点 | 执行 shell 命令 | `restored-src/src/tools/BashTool/BashTool.tsx:881` |
| Bash | `shouldUseSandbox` | 决定是否沙箱执行 | `restored-src/src/tools/BashTool/BashTool.tsx:896` |
| Read | `checkPermissions` | Read 权限入口 | `restored-src/src/tools/FileReadTool/FileReadTool.ts:398` |
| Read | `validateInput` | Read 输入校验 | `restored-src/src/tools/FileReadTool/FileReadTool.ts:418` |
| Read | `readFileInRange` 调用 | 核心读取执行 | `restored-src/src/tools/FileReadTool/FileReadTool.ts:1022` |
| Edit | `checkPermissions` | Edit 权限入口 | `restored-src/src/tools/FileEditTool/FileEditTool.ts:125` |
| Edit | `validateInput` | Edit 输入校验 | `restored-src/src/tools/FileEditTool/FileEditTool.ts:137` |
| Edit | `getPatchForEdit` 调用 | 计算差异补丁 | `restored-src/src/tools/FileEditTool/FileEditTool.ts:482` |
| Agent | `runAgent` 调用 | 子代理执行主入口 | `restored-src/src/tools/AgentTool/AgentTool.tsx:736` |
| Agent | `assembleToolPool` 调用 | 组装子代理工具池 | `restored-src/src/tools/AgentTool/AgentTool.tsx:577` |
| Agent | `writeAgentMetadata` 调用 | 记录 agent 元数据 | `restored-src/src/tools/AgentTool/AgentTool.tsx:673` |
