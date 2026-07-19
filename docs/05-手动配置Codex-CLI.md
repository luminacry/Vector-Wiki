# 手动配置 Codex CLI

不使用 CC Switch 时，可直接编辑 Codex 的本地配置。

## 1. 打开配置目录

在文件资源管理器地址栏输入：

```text
%USERPROFILE%\.codex
```

如果目录不存在，请新建。然后创建以下两个文件：

```text
config.toml
auth.json
```

> 注意：密钥文件是 `auth.json`，不是 `auth.toml`。在资源管理器中启用“文件扩展名”，避免文件被保存为 `auth.json.txt`。

## 2. 配置 config.toml

将以下内容写入 `%USERPROFILE%\.codex\config.toml`：

```toml
model_provider = "relay"
model = "<MODEL_ID>"
model_reasoning_effort = "high"
disable_response_storage = true

[model_providers.relay]
name = "<中转站名称>"
base_url = "<API_BASE_URL>"
wire_api = "responses"
requires_openai_auth = true
```

请替换 `<中转站名称>`、`<API_BASE_URL>` 和 `<MODEL_ID>`。`base_url` 通常以 `/v1` 结尾，以中转站控制台说明为准。

`model_reasoning_effort` 常用值为 `medium`、`high` 或 `xhigh`，具体可用范围取决于模型和当前 Codex 版本。遇到参数不支持时，先改为 `high` 或删除这一行。

## 3. 配置 auth.json

将以下内容写入 `%USERPROFILE%\.codex\auth.json`：

```json
{
  "OPENAI_API_KEY": "<API_KEY>"
}
```

将 `<API_KEY>` 替换为控制台创建的真实 Key。JSON 最后一项后面不能加逗号。

## 4. 验证配置文件

PowerShell 中可检查文件是否存在：

```powershell
Test-Path "$env:USERPROFILE\.codex\config.toml"
Test-Path "$env:USERPROFILE\.codex\auth.json"
```

两条命令都应返回 `True`。然后启动：

```powershell
codex
```

若配置未生效，请关闭所有 Codex 和 VS Code 窗口后重试，并参考 [故障排查](08-常见问题与故障排查.md)。

