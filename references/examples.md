# Image 2 General Generator Examples

## OpenAI-Compatible SDK Runner

Keep credentials in environment variables. Do not commit keys.

```python
from openai import OpenAI
from pathlib import Path
from urllib.request import Request, urlopen
from PIL import Image
import base64

client = OpenAI()
out = Path("output/imagegen/result.png")
out.parent.mkdir(parents=True, exist_ok=True)

res = client.images.generate(
    model="gpt-image-2",
    prompt="A photorealistic vertical smartphone photo...",
    size="1024x1536",
    quality="high",
)

item = res.data[0]
if item.b64_json:
    out.write_bytes(base64.b64decode(item.b64_json))
elif item.url:
    req = Request(item.url, headers={"User-Agent": "Mozilla/5.0"})
    with urlopen(req, timeout=120) as r:
        out.write_bytes(r.read())
else:
    raise RuntimeError("No image data or URL in API response")

im = Image.open(out)
print(out.resolve())
print(im.format, im.size, im.mode)
```

## Multi-Reference Edit Pattern

```python
from openai import OpenAI
from pathlib import Path

client = OpenAI()
refs = [
    Path("identity.png").open("rb"),
    Path("outfit.png").open("rb"),
    Path("scene.png").open("rb"),
]
try:
    res = client.images.edit(
        model="gpt-image-2",
        image=refs,
        prompt="Use image 1 for identity, image 2 for outfit, image 3 for location...",
        size="1024x1536",
        quality="high",
    )
finally:
    for f in refs:
        f.close()
```

If multi-image edit fails on a compatible endpoint, retry with the most important subset, usually identity plus scene, or outfit plus scene.

## HEIC Conversion

Some phones save HEIC files with a `.JPG` extension. Check bytes or install `pillow-heif`.

```python
from pathlib import Path
from PIL import Image
import pillow_heif

pillow_heif.register_heif_opener()
src = Path("input.JPG")
out = Path("output/reference.png")
im = Image.open(src)
im.thumbnail((2048, 2048))
im.convert("RGB").save(out)
```

## Prompt Confirmation Template

```text
我先确认提示词，不直接生成。

参考图角色：
- 图 1：身份连续性
- 图 2：服装设计
- 图 3：场景建筑

拟定提示词：
...

确认后我再生成。
```
