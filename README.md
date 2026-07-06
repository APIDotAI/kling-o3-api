# Kling O3 API with APIDot

Build with the Kling O3 API using APIDot: cURL, Node.js, request variants, pricing, and production notes in one GitHub repo.

[Try on APIDot](https://apidot.ai/models/kling-o3) | [Get API Key](https://apidot.ai/dashboard/api-key) | [API Docs](https://apidot.ai/docs/kling-o3) | [Pricing](https://apidot.ai/pricing) | [Main Examples](https://github.com/APIDotAI/apidot-examples)

## Why this repo exists

Kling O3 video generation for text-to-video, image-to-video, reference-to-video, multi-shot, audio, and 4K short-form video workflows.

This repository turns that APIDot workflow into runnable server-side examples: a verified cURL request, a native Node.js example, request variants, pricing context, and production integration guardrails.

## Overview

Kling O3 uses APIDot's shared async generation workflow. Send `kling-o3/standard`, `kling-o3/pro`, or `kling-o3/4K` in the top-level `model`, optional `callback_url`, and the supported video fields inside `input`. Mode is inferred from inputs: reference images use reference-to-video, image URLs use image-to-video, and prompt-only requests use text-to-video.

## Capabilities

- Use `kling-o3/standard` for lower-cost iteration, `kling-o3/pro` for higher-fidelity previews, and `kling-o3/4K` for high-detail output.
- Send up to two URLs in `input.image_urls` for start-frame or start/end-frame guidance.
- Send up to four URLs in `input.reference_image_urls` when visual references should guide subject, style, or scene direction.
- Keep total duration between 3 and 15 seconds. In multi-shot mode, keep each shot duration between 1 and 12 seconds and keep `sound` set to `true`.
- Store the returned `task_id` and use status polling or `callback_url` for final delivery.

## Common use cases

- Product and marketing asset generation
- Backend media workflow prototypes
- Creative testing and prompt iteration
- Production integrations that need stable API examples

## Pricing on APIDot

Catalog price: Starting at 10 credits per second | Standard no audio: 10 credits/sec ($0.050), Standard with audio: 13 credits/sec ($0.065), Pro no audio: 13 credits/sec ($0.065), Pro with audio: 16 credits/sec ($0.080), 4K: 50 credits/sec ($0.250).

| Tier | Model | Resolution | Credits | APIDot listed price | fal.ai listed price |
| --- | --- | --- | ---: | ---: | ---: |
| Standard | no audio | kling-o3/standard | - | 10 | $0.05 | - |
| Standard | with audio | kling-o3/standard | - | 13 | $0.065 | - |
| Pro | no audio | kling-o3/pro | - | 13 | $0.065 | - |
| Pro | with audio | kling-o3/pro | - | 16 | $0.08 | - |
| 4K | kling-o3/4K | - | 50 | $0.25 | - |

This README uses pricing data currently published in the APIDot model catalog. Check the APIDot model page before high-volume production runs.

## Quick start

    cp .env.example .env
    # Edit .env and set APIDOT_API_KEY
    cd node
    npm start

The same request shape is available as a copy-paste cURL example in curl/generate.md.

## API workflow

```mermaid
flowchart LR
    A[Submit generation request] --> B[Receive data.task_id]
    B --> C{Delivery mode}
    C -->|Polling| D[Check task status]
    C -->|Webhook| E[Receive callback_url event]
    D --> F[Read result URL from finished task]
    E --> F
```

Use polling for local tests and webhook delivery for production queues. Store `data.task_id` before the first status check so retries, callbacks, and result URLs can be reconciled safely.

## Minimal API request

Submit to APIDot:

    POST https://api.apidot.ai/api/generate/submit
    Authorization: Bearer <APIDOT_API_KEY>
    Content-Type: application/json

Primary payload:

```json
{
  "model": "kling-o3/standard",
  "input": {
    "prompt": "A cinematic shot of a lone astronaut standing on a rain-soaked neon city rooftop at night, slow camera push-in, dramatic blue and magenta lighting.",
    "multi_shots": false,
    "duration": 5,
    "sound": false,
    "aspect_ratio": "16:9"
  }
}
```

Submit Kling O3 Standard, Pro, or 4K video generation jobs through APIDot's unified async generation endpoint.

## Model IDs and request variants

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

## Request parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | Target model ID. Supported values are `kling-o3/standard`, `kling-o3/pro`, and `kling-o3/4K`. |
| callback_url | string | no | Optional webhook callback URL for terminal task updates. |
| input.prompt | string | no | Required when `input.multi_shots` is `false`. Describe the scene, subject, motion, camera, pacing, lighting, audio, and style. Maximum length is 2500 characters. |
| input.image_urls | string[] | no | Optional image guidance array. Send up to two image URLs for image-to-video start-frame or start/end-frame guidance. |
| input.reference_image_urls | string[] | no | Optional reference image array. Send up to four image URLs to run reference-to-video mode. |
| input.multi_shots | boolean | yes | Use `false` for single-prompt generation, or `true` to use `input.multi_prompt` for shot-by-shot prompting. |
| input.multi_prompt | object[] | no | Required when `input.multi_shots` is `true`. Each item must include `prompt` and `duration`; each shot duration must be 1-12 seconds, with total duration 3-15 seconds. |
| input.duration | integer | yes | Total video duration in seconds. Supported range is 3-15 seconds. |
| input.sound | boolean | yes | Whether to generate audio. Must be `true` when `input.multi_shots` is `true`. |
| input.aspect_ratio | string | no | Output aspect ratio. Supported values are `16:9`, `9:16`, and `1:1`. This is used for text-to-video and reference-to-video and ignored in image-to-video. |

## Practical integration notes

- Keep APIDot API keys in server-side environment variables.
- Persist selected model, request payload, user ID, and response metadata together.
- Validate source media URLs before submitting requests that depend on source files.
- Avoid logging API keys, private prompts, private media URLs, or callback URLs.
- Store task_id immediately and use polling or callback_url for durable async delivery.

## Response and errors

- `code`: HTTP-style status code. Successful calls return `200`.
- `data.task_id`: Async task identifier returned immediately after submission.
- `data.status`: Initial task status, typically `not_started`.

Common error classes:

- `400 invalid_request`: Missing fields or unsupported parameter combinations.
- `401 authentication_error`: Missing, expired, or invalid Bearer API key.
- `402 insufficient_credits`: The current prepaid balance cannot cover the job.
- `429 rate_limited`: Request rate is temporarily above the current allowed limit.

## Example response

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

- Keep APIDot API keys in server-side environment variables.
- Persist selected model, request payload, user ID, and response metadata together.
- Validate source media URLs before submitting requests that depend on source files.
- Avoid logging API keys, private prompts, private media URLs, or callback URLs.
- Retry transient network failures with backoff, but do not retry unchanged invalid payloads.

## FAQ

### Which model IDs are supported?

Use `kling-o3/standard`, `kling-o3/pro`, or `kling-o3/4K` in the top-level `model` field.

### How is the generation mode selected?

If `reference_image_urls` are present, the request runs as reference-to-video. If only `image_urls` are present, it runs as image-to-video. Otherwise, it runs as text-to-video.

### How do I submit multi-shot video?

Set `input.multi_shots` to `true`, omit `input.prompt`, send `input.multi_prompt`, and keep `input.sound` set to `true`.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- Kling O3 docs: https://apidot.ai/docs/kling-o3
- Kling O3 model page: https://apidot.ai/models/kling-o3
- GitHub repo: https://github.com/APIDotAI/kling-o3-api
- Main examples: https://github.com/APIDotAI/apidot-examples
