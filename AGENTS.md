# AGENTS.md

## Cursor Cloud specific instructions

### 仓库概述

这是一个 GitHub Profile README 仓库（`beiwangnull/beiwangnull`）。以用户名命名的仓库的 `README.md` 会自动渲染在 GitHub 个人主页上。

### 关键特性

- **纯内容仓库**：无应用代码、无依赖、无构建系统、无服务需要启动。
- **核心功能**：编辑 `README.md`，推送到 `main` 分支后 GitHub 自动渲染为个人主页。
- **无 lint/test/build**：当前无相关配置，如后续添加静态站点生成器或其他工具需重新评估。

### 开发注意事项

- 无需安装任何依赖，`git` 是唯一需要的工具。
- 修改 `README.md` 后直接 push 到 `main` 即可在 GitHub 个人主页生效。
- 如果后续引入 Markdown lint 工具（如 `markdownlint`）或静态站点生成器（如 Jekyll / Hugo），需更新此文件并重新配置环境。
