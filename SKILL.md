---
name: image2-general-generator
description: General image 2 generation workflow for Codex. Use when Codex needs to draft, confirm, run, save, or iterate image 2 prompts through an OpenAI-compatible Images API, including reference-image generation/editing, prompt translation, phone-photo realism, scene matching, output naming, validation, compatible endpoint setup, and troubleshooting API responses that return URLs instead of base64.
---

# Image 2 General Generator

Use this skill for practical image 2 generation tasks, especially with OpenAI-compatible image endpoints and local saved outputs.

## Core Rules

- Confirm the prompt before generation when the user requests confirmation or has established that preference.
- Do not expose API keys in final answers, files, GitHub uploads, or shell output summaries.
- Use `OPENAI_API_KEY` and `OPENAI_BASE_URL` as process environment variables. Never hard-code credentials into scripts.
- Save outputs under a clear project folder such as `output/imagegen/`.
- Do not overwrite previous outputs unless explicitly asked.
- Report final path, image format, dimensions, and model.

## Prompt Confirmation

Before calling the API, show:

- The full prompt in the generation language, usually English for image 2.
- A Chinese translation or concise Chinese explanation when the user is Chinese.
- The reference images and their roles.
- Any important tradeoff, such as preserving logos vs avoiding garbled text.

Proceed only after the user confirms.

## Prompt Strategy

Use the lowest amount of text that reliably communicates the task, but do not collapse complex reference-image tasks into a one-sentence prompt.

- Use detailed prompts for continuity, exact outfits, real locations, multi-prop scenes, or corrections.
- Avoid one-sentence prompts for same-person continuity, exact outfit matching, real-place scene matching, brand/logo control, or phone-photo motion/camera behavior. Prior testing found them unsuitable for these cases.
- Use a one-sentence prompt only as a clearly labeled comparison experiment when the user explicitly asks.
- Do not describe every visible detail if a reference image already controls it well.
- If the model ignores a detail, strengthen only that detail in the next iteration.

## Reference Image Roles

Label reference images internally and in the prompt:

- Identity reference: preserves a person/coser/character across generations.
- Outfit/design reference: preserves costume, accessories, colors, and proportions.
- Scene/location reference: preserves architecture, lighting, layout, signage, and crowd context.
- Prior result reference: preserves the style and continuity of a previous generated output.

If an image has the wrong extension, inspect file bytes. HEIC files may be mislabeled as `.JPG`; convert them to PNG before use.

## API Pattern

Prefer the OpenAI SDK when the endpoint is OpenAI-compatible:

```powershell
$env:OPENAI_API_KEY = '<set locally, do not commit>'
$env:OPENAI_BASE_URL = 'https://example-compatible-endpoint/v1'
```

Use `images.edit` when reference images are supplied and the endpoint supports it. Use `images.generate` for pure text-to-image.

Handle both response forms:

- `b64_json`: decode base64 and write bytes.
- `url`: download the returned URL and write bytes.

Some compatible endpoints return `url` even when a bundled CLI expects `b64_json`. In that case, use a small SDK runner or adjust the calling code for the current task without committing credentials.

## Output Validation

After generation:

1. Open the file with Pillow or another image library.
2. Print format, dimensions, and mode.
3. Confirm the saved path.
4. If the result misses a major requirement, revise the prompt with one targeted change.

## Common Prompt Blocks

### Photorealistic Phone Photo

```text
Vertical first-person smartphone snapshot, casual handheld framing, mild wide-angle perspective, phone HDR, auto white balance, compressed dynamic range, realistic noise, imperfect composition, not professional studio photography.
```

### Night Motion Blur

```text
Because the subject is walking at night in insufficient light, include realistic motion blur: background pedestrians are streaked or blurred, nearby lights have slight trails, moving arms and hair have mild blur, while the face remains recognizable but not studio-sharp.
```

### Real Location Reference

```text
Use the scene reference image as the architectural and location reference. Match its building shapes, plaza layout, lighting, pavement pattern, storefront forms, and crowd context.
```

### Logo Policy

Default conservative policy:

```text
Avoid readable logos and storefront text.
```

When the user wants a real logo preserved:

```text
Keep only the real signage visible in the reference image as part of the location background. Do not invent extra unrelated brand signs.
```

## Troubleshooting

- If a saved file fails to open, inspect whether the response returned a URL instead of base64.
- If a local JPG cannot be decoded, check whether it is actually HEIC and convert it.
- If the result looks generic, add a scene reference or concrete architecture details.
- If the outfit drifts, use the outfit reference as an edit input and say not to use generic/classic variants.
- If branding disappears, remove "avoid readable logos" and explicitly preserve the real storefront signage.
- If text/logos become garbled, revert to the conservative no-readable-text policy.

## Reference Examples

Read [examples.md](references/examples.md) for reusable API runner snippets and prompt templates.
