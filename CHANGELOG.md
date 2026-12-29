# Changelog

## 1.0.6 — 2026-12-29

- 确认兼容 DSH **0.4.0-rc.1**：`tools.getAll()` / `tools.restrict()`、`tools/change`、`agent/created`（串行 await）、`agent/disposed`、`agentPresets.acquireScope/composedPreset`、Cordis `{ global: true }` 监听选项均保留；本机实测新派子代理在 `agent/created` 即受限（`subagent_tool_report` 显示 preset cordis 保留 35 个工具）。
- `engines.dsh` 放宽为 `>=0.2.2-rc.3 <0.5.0-0`；README 兼容性表更新（新增 DSH 0.4.x 与 0.4.0-rc.1 实测）。
- 无代码改动。

## 1.0.5 — 2026-12-21

- README 重写推广信息：新增「它解决什么问题」「前后对比」「安装」（补 `dsh plugin --profile web add github:...` 命令）、「反馈」「收录声明」（dsh-plugin.org 收录授权）。
- 无代码改动。

## 1.0.4 — 2026-12-21

- 兼容性声明写准：`engines.dsh` 由 `>=0.2.2-rc.3` 收紧为 `>=0.2.2-rc.3 <0.4.0-0`。
- README 增加「兼容性」一节，说明 DSH 0.2.x（`tools.definitions()`）/ 0.3.x（`tools.getAll()`）双兼容、`tools/change` 重算与 dsh.so 实测版本；旧版本号（1.0.1）与旧验证描述更新为 1.0.4 / 0.3.0-rc.4；dsh.so 安装徽章更新到 `0.3.0-rc.1`。

## 1.0.3 — 2026-12-15

- **适配 DSH 0.3.0**：`ctx.tools.definitions()` 改名为 `ctx.tools.getAll()`。旧代码的守卫 `typeof tools.definitions !== 'function'` 在新版本上为真，导致**所有子代理都被「跳过」、白名单完全失效**（子代理拿到全部全局工具）。现在 `getAll()` 优先、`definitions()` 回退。
- **监听 `tools/change` 重算白名单**：preset / 全局层有工具晚注册时，重建 allow 名单（工具变化就补上；不变的跳过，避免自激）。

## 1.0.2 — 2026-12-06

- **新增 `extraAllow`**：把「挂在全局层、但子代理确实需要」的工具补回白名单，不必为此放宽整条限制。支持组名 / 工具名 / 通配符。
- **新增 `teamAllow`（默认 `["team_task_*"]`）**：Team 成员的保底放行。`team_task_*` 注册在全局层，会被差集剥离，而通过 Team 创建的子代理又确实需要它们；默认放行可以防止主代理漏配。
- 修复：`allow` 计算里使用了未定义的 `globToRegExp`（此前只有精确匹配，没有该函数），会导致限制失败并降级放行。

## 1.0.1 — 2026-11-17

- README 加了 dsh.so 徽章（安装验证等级 + 风险评级）。

## 1.0.0 — 2026-11-15

首个正式版本。相对 0.1.0（测试期）：

- 在真实 DSH 0.2.2-rc.3 环境完成端到端验证：
  - 判据 `session.header.origin === 'subagent'` 成立，主代理不误伤
  - 子代理的工具被正确收窄到它自己 preset 声明的那些
  - 主代理的工具表不受影响
- 明确适用边界：本插件**不负责**选择或改变子代理使用的预设；preset 自己声明的工具原样保留。

## 0.1.0 — 2026-11-15（测试期）

首个版本。

- 用 `agent.session.header.origin === 'subagent'` 识别子代理，主代理不动。
- 施加 `tools.restrict({ allow })`，`allow` 是「preset 视角工具名 − 全局层工具名」的差集，
  因此只保留该子代理自己 preset 声明的工具。
- 修正了一个常见误解：`restrict({ allow: [] })` 会把 preset 自己的工具一起挡掉，
  因为 preset 的行挂在独立的 standing scope 上（详见 `docs/01-源码核实报告.md`）。
- 只读报告工具 `subagent_tool_report`，派活前可自检某个 preset 还剩几个工具。
- 补扫已存在的 agent（插件晚于会话加载的情况）。
- 急救开关：`DSH_SUBAGENT_TOOL_GUARD_OFF=1`。
