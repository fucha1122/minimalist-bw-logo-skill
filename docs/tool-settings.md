# AI Tool-Specific Settings

Optimized parameters for each major AI image generation platform.

---

## Midjourney

### Recommended Parameters

| Parameter | Value | Reason |
|-----------|-------|--------|
| `--ar` | `3:4` | Optimal for 4×6 grid layout |
| `--s` (stylize) | `150-250` | Enough style without losing control |
| `--style` | `raw` | Less Midjourney "beautification" |
| `--no` | `color, gradient, 3d, shadow, mockup` | Enforce B&W constraints |
| `--q` | `1` (default) | Standard quality sufficient |
| `--v` | `6` or `6.1` | Latest version for best text rendering |

### Full Suffix
```
--ar 3:4 --s 200 --style raw --no color, gradient, 3d, shadow, mockup, background texture, illustration, photograph
```

### Tips
- Use `--style raw` for more literal interpretation
- If text rendering is poor, add "clearly legible text" to prompt
- For higher detail: use `--q 2` but expect longer generation
- Midjourney v6+ handles text significantly better than v5

### Troubleshooting
| Issue | Fix |
|-------|-----|
| Colors appearing | Add `monochrome, black ink on white paper` to prompt |
| Too illustrative | Add `graphic design, vector, flat` |
| Text unreadable | Add `clean typography, legible text` |
| Grid not 4×6 | Add `4 columns 6 rows evenly spaced grid` explicitly |

---

## DALL·E 3 (ChatGPT / API)

### Recommended Settings

| Setting | Value |
|---------|-------|
| Size | `1024×1792` (portrait) |
| Quality | `hd` |
| Style | `natural` (less "DALL·E look") |

### Prompt Appendix
Add to the end of the main prompt:
```
Output as a single flat image on pure white background. No perspective, no 3D effects, no lighting effects. Print-ready quality. Graphic design style, not illustration. Each logo is a distinct minimalist mark. Vector aesthetic, sharp edges.
```

### Tips
- DALL·E 3 tends to add unwanted shadows — explicitly state "no shadows, no depth"
- It handles text better than Midjourney in many cases
- For more control, use the API with `style: natural`
- May need to regenerate 2-3 times for optimal grid layout

### Troubleshooting
| Issue | Fix |
|-------|-----|
| Too realistic/3D | Add "flat graphic design, no depth, 2D only" |
| Missing logos in grid | Specify "exactly 24 logos, 4 per row, 6 rows" |
| Unwanted decorations | Add "no borders, no frames, no ornaments" |
| Text issues | Add "professionally typeset, correct English spelling" |

---

## Stable Diffusion (SDXL / SD 1.5)

### Recommended Settings

| Setting | Value |
|---------|-------|
| Steps | 30-50 |
| CFG Scale | 7-9 |
| Size | 768×1024 or 832×1216 |
| Sampler | DPM++ 2M Karras |
| Model | SDXL base + refiner |

### Positive Prompt Enhancement
Prepend to the main prompt:
```
(masterpiece, best quality:1.2), graphic design, logo exploration board, minimalist, black and white, vector art style, clean edges, professional design studio output,
```

### Negative Prompt
```
color, colorful, gradient, 3d render, 3d, cgi, shadow, drop shadow, mockup, background texture, illustration, cartoon, anime, watermark, border, frame, photograph, realistic, blurry, low quality, worst quality, jpeg artifacts, watermark, signature, text watermark
```

### Tips
- SDXL handles this style much better than SD 1.5
- Consider using a logo-specific LoRA if available
- ControlNet with a grid layout reference can help enforce the 4×6 structure
- Higher CFG (8-10) gives more prompt adherence
- May need inpainting for individual logos that don't render well

---

## Ideogram

### Recommended Settings

| Setting | Value |
|---------|-------|
| Style | Design |
| Aspect Ratio | 3:4 |
| Magic Prompt | OFF (use your own prompt verbatim) |

### Tips
- Ideogram excels at text rendering — often best for readable brand names
- Turn off "Magic Prompt" to maintain exact control
- Use "Design" style preset for graphic/logo output
- Generally produces cleaner grid layouts than other tools

---

## Leonardo AI

### Recommended Settings

| Setting | Value |
|---------|-------|
| Model | Leonardo Diffusion XL |
| Preset | None / Graphic Design |
| Size | 768×1024 |
| Guidance | 7-9 |
| Steps | 30+ |

### Negative Prompt
```
color, colorful, 3d, shadow, texture, background pattern, illustration style, cartoon, anime, photograph
```

---

## Flux (Black Forest Labs)

### Recommended Settings

| Setting | Value |
|---------|-------|
| Model | Flux Pro / Flux Dev |
| Steps | 25-50 |
| Guidance | 3.5-5 |
| Size | 768×1024 |

### Tips
- Flux has strong text rendering capabilities
- Lower guidance scale (3.5-4) for more creative output
- Higher guidance (5+) for more prompt adherence
- Excellent at maintaining grid consistency

---

## General Best Practices (All Tools)

1. **Iterate**: First generation is rarely perfect — generate 3-4 variants
2. **Grid enforcement**: If the tool struggles with 4×6, try "24 logos arranged in a grid" 
3. **Text quality**: Always review generated text for gibberish — regenerate if needed
4. **Upscale**: Generate at standard resolution, then upscale for final output
5. **Seed locking**: If one generation is 80% good, lock the seed and adjust prompt
