# infip-2api

A Cloudflare Worker that provides an OpenAI-compatible API for image generation using Infip Pro.

## Features

- OpenAI-compatible `/v1/chat/completions` endpoint
- Multiple image generation models (nano-banana, flux-schnell, sdxl, etc.)
- Image-to-image generation support
- Concurrent image generation (up to 5 images)
- Built-in Web UI with gallery view
- Anti-rate-limit retry mechanism

## Deployment

### Cloudflare Workers

1. Install Wrangler CLI:
   ```bash
   npm install -g wrangler
   ```

2. Login to Cloudflare:
   ```bash
   wrangler login
   ```

3. Deploy:
   ```bash
   wrangler deploy worker.js
   ```

### Local Development

```bash
wrangler dev worker.js
```

## Usage

### API Endpoint

```
POST /v1/chat/completions
```

### Example Request

```bash
curl -X POST https://your-worker.workers.dev/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 1" \
  -d '{
    "model": "nano-banana",
    "messages": [{"role": "user", "content": "a cute cat"}],
    "stream": true
  }'
```

### Available Models

- `nano-banana` (default)
- `img3`
- `img4`
- `qwen`
- `flux-schnell`
- `lucid-origin`
- `phoenix`
- `sdxl`
- `sdxl-lite`
- `gemini-2.0-flash-preview-image-generation`

### Aspect Ratio

Add `--ar` flag to your prompt:
- `--ar 1:1` (Square, default)
- `--ar 16:9` (Landscape)
- `--ar 9:16` (Portrait)

## Web UI

Visit the root URL of your deployed worker to access the built-in Web UI with:
- Model selection
- Aspect ratio picker
- Concurrency slider
- Image upload for image-to-image
- Real-time generation logs
- Image gallery with download

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `API_MASTER_KEY` | API authentication key | `1` |

## License

MIT
