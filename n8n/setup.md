# n8n Integration Guide

## Option A: Native MCP Client Tool Node (recommended)

1. Add an **MCP Client Tool** node to your AI Agent workflow.
2. Set **Transport** to **HTTP Streamable**.
3. Set **Endpoint** to `https://api.zaikan.design/mcp/v1`.
4. Add a Header credential:
   - Name: `Authorization`
   - Value: `Bearer im_test_YOUR_KEY` (switch to `im_live_...` once tested)
5. Expose only the tools your workflow needs (for example: `list_models`, `quote_image`, `generate_image`, `get_task_status`).

## Option B: Pure HTTP Request Nodes (deterministic batch pipeline)

1. **HTTP Request (Quote — free)**
   - Method: `POST`
   - URL: `https://api.zaikan.design/v1/models/estimate`
   - Body (JSON):
     ```json
     {
       "model_id": "video/v02",
       "resolution": "720p",
       "duration_sec": 4,
       "aspect_ratio": "16:9"
     }
     ```
2. **IF Node (Budget Guardrail)**
   - Proceed only if `{{$json.data.credits}} <= <your_max_credits>`.
3. **HTTP Request (Create Task)**
   - Method: `POST`
   - URL: `https://api.zaikan.design/v1/tasks/create`
   - Auth: Header `Authorization: Bearer <your_key>`
4. **Wait (5–10s) → HTTP Request (Poll)**
   - Method: `GET`
   - URL: `https://api.zaikan.design/v1/tasks/{{$json.data.task.id}}`
   - Loop until `data.task.status` is `succeeded`, `failed`, or `refunded`.
5. **Download & Store**
   - Signed file links (`/v1/files/{assetId}?token=...`) expire in **5 minutes**. Immediately download and upload to your S3/R2/Drive node.
