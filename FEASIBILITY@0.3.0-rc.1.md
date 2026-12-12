# 适配 DSH 0.3.0-rc.1（版本门槛）

## 2026-12-12 版本要求对齐

### 目的与范围

- **问题**：升级后本 bundle 被 `incompatible-version` 拒绝
  （`requirements: {"@deepseek-ai/dsh":"^0.2.2-rc.1"}`）。
- **范围**：版本要求、插件版本与文档；不改运行期代码。

### 可行性

- 本插件注册 `conversation.chat.node`（仍是 keyed slot），`inject` 只提供
  `createUserTextEvaluator`，没有注入 `hooks: { presentation }`；0.3 把
  `usePresentation` 改为由槽位下发，对未注入它是纯增量。
- `MarkdownText` / `QuotePreview` / `ReferenceChip` / `Tooltip` / `JsonBlock`
  / `writeClipboard` 与所用图标在 0.3 的 `ui-primitives` 仍导出；
  `createRoot` / `createPortal` 用法与 React 19 兼容。
- `npm run build`（含 lifecycle 用例）全绿。

### 核心进路

- `engines.dsh: "^0.3.0-rc.1"` + peer 同步；版本提升为 `3.1.3`；README 的
  兼容性段落改写为新范围。

### 问题与解决办法

- 无代码问题；Factory 根元素与 list 行根都是 `display:contents` 包装，本插件
  只用后代选择器，不受影响。
- 验证：构建全绿；重启 Host 后发送含引用/引用块/附件的消息确认渲染与 React
  警告情况。
- **运行期验证（已在本会话完成）**：重新启用后返回 `application: applied`，
  Host 行 `include:dsh-enhanced-prompt` 为 `fiberPhase: active`；
  `conversation.chat.node` 的 `user` / `steering` 以 `priority: -1` active，
  内置同名渲染器 inactive，说明接管已生效。无需重启。
