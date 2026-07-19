# Claude Code 配置

本页仅适用于中转站明确支持 Claude Code 兼容接入的情况。接口地址、变量名和支持模型可能与 Codex 不同，发布前必须用真实账号验证。

## 前提条件

- 已安装 Node.js 和 Git。
- 已按照 Claude Code 官方说明完成安装。
- 已在中转站控制台创建 API Key。
- 中转站文档明确说明支持 Claude Code。

## 使用 CC Switch

1. 在 CC Switch 中新增供应商。
2. 应用类型选择 `Claude`，不要选择 `Codex`。
3. 填写中转站为 Claude Code 提供的 API 地址和 API Key。
4. 选择中转站明确支持的模型。
5. 保存并启用该供应商。

在中转站控制台的 API Key 操作菜单中选择“CC 切换”：

![在 API Key 菜单中选择 CC 切换](../assets/wiki/claude-cc-switch-01-4c3a85aeec.png)

*图：从要使用的 API Key 进入 CC Switch 导入。*

在导入弹窗中将应用切换为 `Claude`：

![选择 Claude 并填写导入名称](../assets/wiki/claude-cc-switch-02-e8fdcedb5f.png)

*图：应用类型必须选择 Claude，名称可以自定义。*

选择需要使用的模型：

![为 Claude 配置选择模型](../assets/wiki/claude-cc-switch-03-746cd64195.png)

*图：只选择中转站明确支持 Claude Code 接入的模型。*

检查信息并确认导入：

![在 CC Switch 中确认 Claude 供应商配置](../assets/wiki/claude-cc-switch-04-5d75a2478d.png)

*图：导入后在 CC Switch 中启用新供应商。*

> 不要直接把 Codex 的 `<API_BASE_URL>` 当成 Claude Code 地址，除非中转站明确说明二者相同。

## 验证

```powershell
claude
```

进入后发送一条测试消息。需要切换模型时，输入：

```text
/model
```

![在 Claude Code 中查看导入的模型列表](../assets/wiki/claude-cc-switch-05-aca9fd49f1.png)

*图：打开模型列表并确认导入的模型可见。截图中的模型仅作示例。*

## 常见问题

- `claude` 命令不存在：先按 Claude Code 官方文档完成安装，再重开终端。
- 模型列表为空：确认 CC Switch 中的应用类型选择了 Claude。
- 请求鉴权失败：检查 Claude Code 对应的 API 地址和 Key，不要混用 Codex 配置。
- 导入后仍使用旧配置：完全退出 Claude Code 后重新启用供应商。
