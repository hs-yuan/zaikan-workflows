# zaikan-workflows

Ready-to-use automation workflows, client configs, and agent prompt templates for **[zaikan.design](https://zaikan.design)** — covering **n8n**, **Dify / Coze**, **WorkBuddy**, and **e-commerce product listing cleanup**.

- **API Keys & Console**: [zaikan.design/agent](https://zaikan.design/agent)
- **Live Docs (no auth)**: [api.zaikan.design/mcp/docs](https://api.zaikan.design/mcp/docs)
- **Chinese README**: [README.zh-CN.md](./README.zh-CN.md)

## Included templates

| Path | Description |
| --- | --- |
| [`workbuddy/mcp.json`](./workbuddy/mcp.json) | Ready-to-use Streamable HTTP MCP config for WorkBuddy (uses `${ZAIKAN_API_KEY}`) |
| [`n8n/setup.md`](./n8n/setup.md) | Step-by-step n8n integration (native MCP Client node + HTTP Request quote → create → poll) |
| [`recipes/ecommerce-listing-cleanup.md`](./recipes/ecommerce-listing-cleanup.md) | Batch product image cleanup pipeline (`remove_text`, `remove_watermark`, `bg_white`, `upscale`) via MCP `clean_for_listing` |
| [`prompts/agent-system-prompt.md`](./prompts/agent-system-prompt.md) | Reusable system prompt (EN + ZH) so any agent checks models, quotes before spending, and handles polling safely |

## Quick safety rules

- Start with a free **`im_test_...`** test key before switching to `im_live_...`.
- Scope each workflow's key narrowly (`clean`, `gen`, or `video`) and set a daily cap.
- Never paste API keys into prompts, URLs, or public workflow exports.
- Result download URLs (`/v1/files/{assetId}?token=...`) expire after **5 minutes** — save or upload outputs inside the same workflow run.

## License

[MIT License](./LICENSE)
