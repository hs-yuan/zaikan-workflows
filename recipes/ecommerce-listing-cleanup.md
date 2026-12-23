# E-Commerce Listing Cleanup Pipeline (`clean_for_listing`)

Clean raw authorized product photos in a single MCP tool call using **`clean_for_listing`** (requires the `clean` API key scope).

## Available steps

| Step | What it does |
| --- | --- |
| `remove_text` | Removes overlaid text labels |
| `remove_watermark` | Removes watermarks from images you own or have permission to edit |
| `bg_white` | Removes background for a clean listing visual |
| `upscale` | Enhances resolution for sharper product thumbnails |

Default order when `steps` is omitted: `["remove_text", "remove_watermark", "bg_white", "upscale"]`.

## Example MCP JSON-RPC call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "clean_for_listing",
    "arguments": {
      "image_url": "https://your-storage.example.com/product.jpg",
      "steps": ["remove_text", "bg_white", "upscale"]
    }
  }
}
```

## Notes

- Check `list_models` or your account wallet first to confirm available credits.
- Any failed step automatically refunds credits for that step.
- Watermark removal must only be used on media you own or have authorization to edit.
- Download outputs immediately — signed download links expire after **5 minutes**.
