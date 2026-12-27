# 适配 DSH 0.4.0-rc.1（版本门槛）

## 2026-12-27 升级适配（v3.1.4）

### 目的与范围

- **问题**：DSH 升级到 `0.4.0-rc.1` 后，本 bundle 因 `engines.dsh: ^0.3.0-rc.1` 不匹配而被 `incompatible-version` 拒绝，无法启用。
- **范围**：版本范围、插件版本与 README；不改运行期代码。

### 可行性

- 安装的 `@deepseek-ai/dsh` 清单版本为 `0.4.0-rc.1`；《综合更新指南》与《插件更新专门指南》逐节核对后，本插件未使用其中任何被改名、移除或收紧的接口：`conversation.chat.node` 槽位、`MarkdownText`、`QuotePreview`、引用与附件渲染用法均不在 0.4 迁移项内。
- 项目没有 `.ts` 文件或 LLM 类型声明；未设置 `newFilePreview`、聊天正文宽度变量或滚动标记。

### 核心进路

- `package.json`：`engines.dsh` 与 `peerDependencies["@deepseek-ai/dsh"]` 改为 `^0.4.0-rc.1`，插件版本提升为 `3.1.4`。
- README：Harness 版本声明与兼容范围更新为 `0.4.0-rc.1` / `^0.4.0-rc.1`，说明与 `0.3.x` 及更早版本不兼容。
- 不修改 Host/Client 运行代码与构建依赖。

### 问题与解决办法

- 无源码问题；`npm run verify` 全绿（manifest、解析、Host 契约与 lifecycle 测试）；验证前清理了系统自动重建的 `.DS_Store`。`plugin_manager.list_bundles` 显示本 bundle 为 `enabled: true` 且无 `error`。
- **运行期验证（2026-12-27 重启后）**：`plugin_manager.list_plugins` 中 `include:dsh-enhanced-prompt` 为 `enabled: true`、`fiberPhase: active`、无错误；`list_bundles` 中本 bundle 版本 `3.1.4`、`enabled: true`、`error: null`；用户重启后肉眼检查 UI 无错误、新建会话正常，未观察到 prompt 渲染异常。
