# Kling O3 cURL Quickstart

## What this example shows

This example shows how to call Kling O3 through APIDot with a server-side API key.

## Requirements

- An APIDot account.
- An APIDot API key stored server-side.
- `curl` installed locally.
- A backend or terminal environment that does not expose API keys to browser code.

## Environment variables

Use placeholders only. Do not commit real credentials.

```env
APIDOT_API_KEY=YOUR_API_KEY_HERE
```

## How to run

Add `callback_url` only when you have a real webhook receiver.

```bash
export APIDOT_API_KEY="YOUR_API_KEY_HERE"

curl --fail-with-body --request POST \
  --url https://api.apidot.ai/api/generate/submit \
  --header "Authorization: Bearer $APIDOT_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "kling-o3/standard",
  "input": {
    "prompt": "A cinematic shot of a lone astronaut standing on a rain-soaked neon city rooftop at night, slow camera push-in, dramatic blue and magenta lighting.",
    "multi_shots": false,
    "duration": 5,
    "sound": false,
    "aspect_ratio": "16:9"
  }
}'
```

Store the returned `data.task_id`, then poll status:

```bash
curl --fail-with-body --request GET \
  --url https://api.apidot.ai/api/generate/status/task-unified-example \
  --header "Authorization: Bearer $APIDOT_API_KEY"
```

## Request variants

### Standard text-to-video

```json
{
  "model": "kling-o3/standard",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A cinematic shot of a lone astronaut standing on a rain-soaked neon city rooftop at night, slow camera push-in, dramatic blue and magenta lighting.",
    "multi_shots": false,
    "duration": 5,
    "sound": false,
    "aspect_ratio": "16:9"
  }
}
```

### Pro image-to-video

```json
{
  "model": "kling-o3/pro",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A cinematic push-in shot of the lighthouse as waves crash against the cliff under storm clouds.",
    "image_urls": [
      "https://your-domain.com/start-frame.png",
      "https://your-domain.com/end-frame.png"
    ],
    "multi_shots": false,
    "duration": 8,
    "sound": true,
    "aspect_ratio": "16:9"
  }
}
```

### 4K reference-to-video

```json
{
  "model": "kling-o3/4K",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A fashion portrait comes to life as the model turns toward the camera and walks through a minimalist studio.",
    "image_urls": [
      "https://your-domain.com/start-frame.png"
    ],
    "reference_image_urls": [
      "https://your-domain.com/reference-1.png",
      "https://your-domain.com/reference-2.png"
    ],
    "multi_shots": false,
    "duration": 5,
    "sound": true,
    "aspect_ratio": "1:1"
  }
}
```

## Expected response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "output": {
      "files": [
        {
          "file_url": "https://example.com/generated-video.mp4",
          "file_type": "video"
        }
      ]
    },
    "error_message": null
  }
}
```

## Production notes

- Keep APIDot API keys on the server side only.
- Store selected model, request payload, user ID, and response metadata together for support and retries.
- Store `data.task_id` before polling or waiting for a webhook.
- Poll at a moderate interval and avoid hot loops.
- Treat `finished` and `failed` as terminal states.

## Common mistakes

- Committing a real API key or `.env` file.
- Calling APIDot directly from browser code.
- Reusing request fields from a different model without checking this model's docs.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- Kling O3 docs: https://apidot.ai/docs/kling-o3
- Kling O3 model page: https://apidot.ai/models/kling-o3
- GitHub: https://github.com/APIDotAI
- Examples: https://github.com/APIDotAI/apidot-examples
