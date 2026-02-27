---
name: nano-banana
description: Generate or edit images via Gemini Image Model (Nano Banana 2 & Nano Banana Pro).
homepage: https://ai.google.dev/
metadata:
  {
    "openclaw":
      {
        "emoji": "🍌",
        "requires": { "bins": ["uv"], "env": ["GEMINI_API_KEY"] },
        "primaryEnv": "GEMINI_API_KEY",
        "install":
          [
            {
              "id": "uv-brew",
              "kind": "brew",
              "formula": "uv",
              "bins": ["uv"],
              "label": "Install uv (brew)",
            },
          ],
      },
  }
---

# Nano Banana (Gemini Image Models)

Use the bundled script to generate or edit images.

## Models

| Friendly Name    | Model ID                            | Notes   |
|------------------|-------------------------------------|---------|
| Nano Banana 2    | `gemini-3.1-flash-image-preview`    | Default |
| Nano Banana Pro  | `gemini-3-pro-image-preview`        |         |

Generate

```bash
uv run {baseDir}/scripts/generate_image.py --prompt "your image description" --filename "output.png" --resolution 1K
```

Generate with a specific model

```bash
uv run {baseDir}/scripts/generate_image.py --prompt "your image description" --filename "output.png" --model gemini-3-pro-image-preview
```

Edit (single image)

```bash
uv run {baseDir}/scripts/generate_image.py --prompt "edit instructions" --filename "output.png" -i "/path/in.png" --resolution 2K
```

Multi-image composition (up to 14 images)

```bash
uv run {baseDir}/scripts/generate_image.py --prompt "combine these into one scene" --filename "output.png" -i img1.png -i img2.png -i img3.png
```

API key

- `GEMINI_API_KEY` env var
- Or set `skills."nano-banana-pro".apiKey` / `skills."nano-banana-pro".env.GEMINI_API_KEY` in `~/.openclaw/openclaw.json`

Notes

- Resolutions: `1K` (default), `2K`, `4K`.
- Models: default is `gemini-3.1-flash-image-preview` (Nano Banana 2). Pass `--model gemini-3-pro-image-preview` for Nano Banana Pro.
- Use timestamps in filenames: `yyyy-mm-dd-hh-mm-ss-name.png`.
- The script prints a `MEDIA:` line for OpenClaw to auto-attach on supported chat providers.
- Do not read the image back; report the saved path only.
