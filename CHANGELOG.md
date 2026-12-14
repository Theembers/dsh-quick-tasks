# Changelog

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.1.1] - 2026-12-14

### Changed

- 兼容 DSH 0.3.0-rc.2：`engines.dsh` 改为 `>=0.3.0-rc.2 <0.4.0-0`。
- 复核宿主/客户端接口在 0.3.0 仍可用：`webServer.register`（默认认证准入）、`ctx.effect`、`ctx.slots.inject/register`、`locale.register`、`uiWorkspace.startSession(workspaceId, { prompt, whenDraftExists })`；`sidebar.panellist` 与 `main` 槽位仍由 `ui-sidebar` / `ui-layout` 声明，代码无需改动。
