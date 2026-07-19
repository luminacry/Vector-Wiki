# VS Code 插件配置

Codex CLI 能正常工作后，可在 VS Code 中安装 Codex 插件。插件通常会复用同一用户目录下的 Codex 配置。

## 前提条件

- 已安装较新版本的 [VS Code](https://code.visualstudio.com/)。
- `codex --version` 能正常返回版本号。
- 在终端运行 `codex` 能正常发送消息并收到回复。

## 安装插件

1. 打开 VS Code。
2. 按 `Ctrl + Shift + X` 打开扩展面板。
3. 搜索 `Codex`。
4. 核对发布者信息后，安装 OpenAI 官方插件。
5. 根据界面提示重新加载 VS Code。

![在 VS Code 扩展面板搜索 Codex](../assets/wiki/vscode-setup-01-8b50c1102b.png)

*图：打开扩展面板并搜索 Codex。*

![安装 VS Code Codex 插件](../assets/wiki/vscode-setup-02-ab5aabe030.png)

*图：核对插件发布者后点击安装。*

## 测试

打开 Codex 面板并发送一条简单消息。如果能正常回复，说明插件已读取本地配置。

![在 VS Code 中打开并测试 Codex](../assets/wiki/vscode-setup-03-35d27d94cd.png)

*图：在 VS Code 中打开 Codex，并发送消息验证配置。界面会随插件版本变化。*

## 插件无法使用

1. 先在 VS Code 的集成终端运行 `codex`，确认 CLI 是否正常。
2. 完全退出并重启 VS Code，使配置重新加载。
3. 确认 VS Code 与配置 Codex CLI 时使用的是同一个 Windows 用户。
4. 确认 `%USERPROFILE%\.codex\config.toml` 和 `auth.json` 存在。
5. 更新 VS Code、Codex CLI 和插件后再次测试。

如果 CLI 正常但插件仍异常，请记录插件错误信息，并在提交工单前隐藏 API Key。
