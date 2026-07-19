# 安装 Codex CLI

## 首次安装

打开 CMD 或 PowerShell：

```powershell
npm install -g @openai/codex
```

验证安装：

```powershell
codex --version
```

返回版本号即表示安装成功。

## 更新到最新版

```powershell
npm install -g @openai/codex@latest
codex --version
```

## 下载慢或安装超时

先检查网络和代理设置。也可以临时使用 npm 镜像：

```powershell
npm install -g @openai/codex --registry https://registry.npmmirror.com
```

镜像只影响 npm 安装包下载，不会修改 Codex 使用的 API 地址。

## 卸载

```powershell
npm uninstall -g @openai/codex
```

卸载 CLI 不会自动删除 `%USERPROFILE%\.codex` 中的本地配置。如需保留配置，请不要删除该目录。

安装完成后，继续 [使用 CC Switch 配置](04-使用CC-Switch配置.md)或[手动配置](05-手动配置Codex-CLI.md)。

