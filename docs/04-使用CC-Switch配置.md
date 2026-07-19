# 使用 CC Switch 配置

CC Switch 适合不想手动编辑配置文件的用户。导入前请先安装 Codex CLI，并在中转站控制台创建 API Key。

## 1. 安装 CC Switch

打开 [CC Switch Releases](https://github.com/farion1231/cc-switch/releases/latest)，下载适合 Windows 的版本并安装。

## 2. 新增 Codex 供应商

不同版本的界面名称可能略有差异，所需信息相同：

在中转站控制台的“API 密钥”页面找到要使用的 Key，打开右侧操作菜单并选择“CC 切换”。

![在 API Key 操作菜单中选择 CC 切换](../assets/wiki/cc-switch-01-33361df64e.png)

*图：从 API Key 的操作菜单进入 CC Switch 导入。*

| 字段 | 填写内容 |
| --- | --- |
| 应用 | Codex |
| 名称 | `<中转站名称>`，可自定义 |
| API 地址 | `<API_BASE_URL>` |
| API Key | 控制台创建的 Key |
| 模型 | `<MODEL_ID>` |
| API 类型 | Responses，若界面提供此选项 |

在导入弹窗中选择 `Codex`，填写名称并选择模型：

![选择 Codex 并填写 CC Switch 导入信息](../assets/wiki/cc-switch-02-3c898bee84.png)

*图：应用选择 Codex，名称可自定义，模型以控制台当前提供的列表为准。*

保存后，将刚创建的供应商设为当前启用配置。

![在 CC Switch 中确认并导入供应商配置](../assets/wiki/cc-switch-03-e08f9885e5.png)

*图：检查供应商信息后确认导入并启用。*

## 3. 验证配置

完全退出已经打开的 Codex、终端和 VS Code，再重新打开终端：

```powershell
codex
```

发送一条测试消息。成功收到回复后，可输入 `/model` 查看模型。

## 注意事项

- 在第三方工具中粘贴 API Key 前，请确认软件来源可信。
- 切换供应商会改写本机配置，已有自定义配置应先备份。
- 导入后如果仍连接旧地址，重启 Codex 和 VS Code。
- CC Switch 页面字段与本文不一致时，以当前版本界面为准，核心是 API 地址、Key、模型和 Responses API 类型。
