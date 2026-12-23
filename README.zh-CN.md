# zaikan-workflows（自动化工作流与 Agent 模板）

面向 **[再看（zaikan.design）](https://zaikan.design)** 的自动化工作流与接入模板集合，覆盖 **n8n、Dify / Coze、WorkBuddy** 以及 **电商商品图批量清洗流程**。

- **密钥管理**：[zaikan.design/agent](https://zaikan.design/agent)
- **在线免鉴权文档**：[api.zaikan.design/mcp/docs](https://api.zaikan.design/mcp/docs)
- **English README**: [README.md](./README.md)

## 包含内容

| 路径 | 说明 |
| --- | --- |
| [`workbuddy/mcp.json`](./workbuddy/mcp.json) | WorkBuddy Streamable HTTP MCP 配置（读取 `${ZAIKAN_API_KEY}`） |
| [`n8n/setup.md`](./n8n/setup.md) | n8n 接入步骤（MCP 节点 + HTTP 询价/创建/轮询流程） |
| [`recipes/ecommerce-listing-cleanup.md`](./recipes/ecommerce-listing-cleanup.md) | 电商商品图清洗流水线（去文字 / 去水印 / 白底 / 超分）调用说明 |
| [`prompts/agent-system-prompt.md`](./prompts/agent-system-prompt.md) | 可直接放进 System Prompt / Skill 的 Agent 执行规范（中英双语） |

## 安全提醒

- 先用 **`im_test_...`** 测试密钥跑通流程，再换正式密钥。
- 按最小权限勾选 `clean` / `gen` / `video`，并设置合理的每日上限。
- 导出或分享工作流前务必移除密钥。结果签名下载链接 **5 分钟有效**，请在同一流程内及时转存。

## 许可

[MIT License](./LICENSE)
