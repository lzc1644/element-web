<!--
Copyright 2026 lzc1644

SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Element-Commercial
Please see LICENSE in the repository root for full details.
-->

# 2026-12-14 上游同步记录

本地 `develop` 从 `910304cf1f` 合入官方 `element-hq/element-web:develop` 的 `0ba20adcdc`。
[上次基线到本次目标](https://github.com/element-hq/element-web/compare/329b011e1e...0ba20adcdc) 包含 380 个提交，涉及 1,718 个文件。
合并前分支为 `backup/develop-before-upstream-2026-12-14`。Web 版本字段仍为 1.12.32。

## 功能取舍

- **搜索和附件**：保留浏览器 Worker、IndexedDB、历史回溯、编辑与撤回处理、文件筛选和虚拟滚动。
  官方 #35967 使用过滤时间线展示线程附件。本地面板直接查询索引，不按线程过滤，因此保留原查询，
  另从房间读取尚未入库的待发送事件，跟踪事件 ID 变化和取消发送。回归测试覆盖线程附件发送中、取消和解密后展示。
- **房间列表**：保留 64px 头像窄栏、连续拖动、宽度记忆、房间名提示和键盘菜单。
  采用官方 #34662 按需挂载悬浮菜单，避免菜单项切换焦点时提前卸载触发按钮，确保 Escape 能恢复焦点。
  窄栏示例和测试沿用官方新版 Storybook 接口。
- **通话**：采用官方 Element Call 组件和内置包 0.30.1。保留开发者 URL 优先于
  `element_call.url`、最后使用内置包的顺序，以及外部服务的 /room 路径、hash 参数和旧版 terminate 权限。
- **启动与构建**：采用官方 #36212 的同步状态判断，同时保留延迟导入以避免循环依赖。
  采用官方 Webpack 配置；浏览器测试保留 Web 和 SDK 类型声明。Web 的 react-virtuoso 复用官方锁定的 4.18.24。

## 验证

- Node 26.13.0、pnpm 12.26.0 冻结锁文件安装、测试准备、全仓类型检查和 Web 生产构建通过。Webpack 有 3 条资源体积和性能提示。
- 定向测试按文件去重：Web 584 项、共享组件 Chromium 238 项通过，包括真实 Worker 和 IndexedDB。两项可选性能基准按配置跳过。
- 生产包配合示例配置、Synapse 测试容器的 Chrome 交互测试共 14 项通过：侧栏 3 项、消息和附件 8 项、真实通话组件 3 项。
  首轮两项在 homeserver 启动时超时，单独重跑通过。已查看 64px 窄栏实际截图。
- 未运行全量测试或 Docker 像素比较，未连接实际自托管通话服务验证音视频收发。官方 PNG 基线原样保留。
