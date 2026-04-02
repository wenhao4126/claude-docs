# ClaudeCode 子专题 02：工具池组装与过滤（tools.ts）

## 核心结论

`restored-src/src/tools.ts` 负责“模型最终能看到哪些工具”。
它是能力面控制的总闸门。

## 1) 基础工具全集

入口：`restored-src/src/tools.ts:193` `getAllBaseTools()`

这里集中声明内置工具，并按 feature/env 控制启停。
例如：
- Agent/Bash/Read/Edit/Write
- Plan/Task/Skill
- 可选实验工具（按 gate）

## 2) deny 预过滤

函数：`filterToolsByDenyRules` `restored-src/src/tools.ts:262`

作用：
- 如果某工具被 blanket deny，直接从工具池剔除
- 模型在提示阶段就看不到它，减少误调用

## 3) getTools：按模式裁剪

入口：`restored-src/src/tools.ts:271`

会根据运行模式做二次裁剪：
- SIMPLE 模式工具集更小
- REPL 模式隐藏某些 primitive tools
- 最终只保留 `isEnabled()` 为 true 的工具

## 4) assembleToolPool：合并 built-in 与 MCP

入口：`restored-src/src/tools.ts:345`

关键点：
- built-in + MCP 合并
- 各自排序（稳定缓存）
- `uniqBy(name)` 去重（内置优先）

这一步决定了“最终执行层”可用工具全集。

## 5) 设计价值

1. 把“工具定义”与“工具可见性策略”分离
2. 通过 deny 预过滤，提前收敛风险能力面
3. 通过稳定排序，提升 prompt cache 命中
4. MCP 与内置统一组装，扩展性好

## 6) 建议联读

- `restored-src/src/Tool.ts`（协议定义）
- `restored-src/src/utils/permissions/permissions.ts`（运行时权限）
- `restored-src/src/tools/AgentTool/AgentTool.tsx`（子代理的工具池使用）

## 第三级补充：时序图（文本版）

启动会话
-> `getAllBaseTools()` 组装基础工具集
-> `filterToolsByDenyRules()` 执行 deny 预过滤
-> `getTools()` 按运行模式裁剪（simple/repl）
-> `assembleToolPool()` 合并 built-in + MCP
-> 去重排序输出最终工具池
-> 模型看到最终可用工具集合

关键状态点：
- 工具全集入口：`restored-src/src/tools.ts:193`
- deny 过滤：`restored-src/src/tools.ts:262`
- 模式裁剪：`restored-src/src/tools.ts:271`
- 合并池：`restored-src/src/tools.ts:345`

## 第三级补充：关键函数索引表

| 函数 | 作用 | 定位 |
|---|---|---|
| `getAllBaseTools` | 组装内置工具全集 | `restored-src/src/tools.ts:193` |
| `filterToolsByDenyRules` | 按 deny 规则预剔除工具 | `restored-src/src/tools.ts:262` |
| `getTools` | 按模式/权限得到内置可用工具 | `restored-src/src/tools.ts:271` |
| `assembleToolPool` | 合并 built-in 与 MCP 工具 | `restored-src/src/tools.ts:345` |
| `getMergedTools` | 获取 built-in + mcp 的合并视图 | `restored-src/src/tools.ts:383` |
| `getToolsForDefaultPreset` | 获取默认预设工具名列表 | `restored-src/src/tools.ts:179` |
