# Windows 环境准备

配置 Codex CLI 前，需要安装 Node.js、npm 和 Git。

## 安装 Node.js

1. 打开 [Node.js 下载页](https://nodejs.org/zh-cn/download)。
2. 选择 Windows 的 `.msi` 安装包。建议安装当前 LTS 版本。
3. 使用默认选项完成安装。
4. 关闭并重新打开命令提示符。

![Node.js 下载页面中的 Windows MSI 安装包入口](../assets/wiki/node-git-01-7f00a9e545.png)

*图：在 Node.js 下载页选择 Windows 安装程序（`.msi`）。页面版本号可能随时间变化。*

验证 Node.js 和 npm：

```powershell
node -v
npm -v
```

两条命令都应返回版本号。

![在命令提示符中检查 node 和 npm 版本](../assets/wiki/node-git-02-20ea4f11e6.png)

*图：`node -v` 与 `npm -v` 均能返回版本号。*

## 安装 Git

从 [Git for Windows 官方发布页](https://github.com/git-for-windows/git/releases/latest)下载安装包。安装时使用默认选项即可。

验证 Git：

```powershell
git --version
```

## 命令仍然找不到

先关闭所有 CMD、PowerShell 和 VS Code 窗口，再重新打开。如果仍然报错：

1. 在 Windows“已安装的应用”中确认软件已经安装。
2. 重新运行安装程序，确认勾选了将程序加入 `PATH` 的选项。
3. 不要手动复制 `node.exe`、`npm.cmd` 或 `git.exe` 到系统目录。

环境检查通过后，继续 [安装 Codex CLI](03-安装Codex-CLI.md)。
