# Skill: Minimalist B&W Logo Exploration Board Generator

## Metadata

```yaml
name: minimalist-bw-logo-exploration
version: 1.0.0
description: Generate a minimalist black & white logo exploration board with 24 unique logo concepts for any given theme.
author: zcao8998
tags: [logo, design, branding, minimalist, black-and-white, prompt-engineering, image-generation]
category: creative/design
input: theme (string) — any brand, product, space, event, concept
output: A single image containing 24 minimalist B&W logo explorations in a 4×6 grid
tools_required: [image_generation]
language: [en, zh]

```

---

## Purpose

This skill enables an AI agent to generate a professional-grade minimalist black & white logo exploration board for **any given theme**. The output simulates a world-class graphic design studio's identity archive / minimalist identity exploration board.

---

## Trigger Conditions

Activate this skill when the user:

- Asks for "logo design", "logo exploration", "brand identity concepts"
- Requests "极简 logo", "黑白 logo", "logo 方案"
- Wants to explore multiple logo directions for a brand/project
- Mentions "logo archive" or "identity exploration"

---

## Workflow Steps

### Step 1: Receive Theme (Required Input)

Ask the user for a theme if not provided. Accept any of:

- Brand name + description
- Product/service category
- Event/space/organization name
- Abstract concept

**Examples**: "Island Public Art Festival", "AI Music Studio", "Sustainable Fashion Brand"

---

### Step 2: Deep Theme Analysis (Agent Thinking)

Before generating, analyze the theme across **9 dimensions**:

1. **Functional Attributes** — What does it DO?
2. **Usage Context** — WHERE and WHEN is it experienced?
3. **Emotional Quality** — What FEELING does it create?
4. **Cultural Context** — What cultural space does it exist in?
5. **Structural Features** — Physical or conceptual structures?
6. **Dynamic Relationships** — What movements or changes are involved?
7. **Symbolic Metaphors** — Deeper meanings and associations?
8. **Brand Personality** — If it were a person, who?
9. **User Perception** — What does the target audience feel?

> Output: Summarize the **Visual Core** (the primary design concept) and **Key Tension** (the contrast that drives creative exploration).

---

### Step 3: Generate the Logo Board

Use the `generate_image` tool with the following prompt template:

Prompt Template (English)

```
Minimalist black and white logo exploration board, 4x6 grid of 24 unique abstract logo designs for [THEME]. Pure white background, black geometric marks, experimental typography, negative space, visual puns, letterforms. Distinct styles: badges, wordmarks, mascots, circular symbols, bold masses, linear marks, letter fusions, constructivist forms. Professional design studio logo archive. Clean, restrained, high-end graphic design.

```

Parameters

| Parameter | Value |
| --- | --- |
| width | 1024 (or 1600 if supported) |
| height | 1400 (or proportional for 3:4 ratio) |
| negative_prompt | `color, gradient, 3d, shadow, mockup, texture, cartoon, watermark, border, photograph, blurry, illustration` |

---

### Step 4: Quality Evaluation

After generation, verify the output against these criteria:

- [ ] ~24 distinct logos visible in a grid
- [ ] Pure black and white (no color)
- [ ] Each logo has a different design approach
- [ ] Text/brand names are legible English (3-10 chars)
- [ ] No 3D, shadows, gradients, or decorations
- [ ] Professional quality, not clip-art

If the output fails quality check, regenerate with adjusted prompt emphasis.

---

### Step 5: Present & Offer Variants

Present the board to the user and offer follow-up options:

1. **Color Exploration** — Apply color to a selected logo
2. **Detail Refinement** — Generate 9 micro-variations of one logo
3. **Application Mockup** — Show logo on business card, t-shirt, app icon, etc.
4. **Full Identity System** — Expand to complete brand guidelines

---

## Design Method Library (24 Methods)

The agent should ensure variety across these approaches:

| # | Method | Description |
| --- | --- | --- |
| 1 | Abstract Mascot | Theme distilled into simplified character |
| 2 | Geometric Badge | Precise geometric emblem/seal |
| 3 | Negative Space | Hidden meaning in white space |
| 4 | Letter Fusion | Initial + concept merged organically |
| 5 | Circular Symbol | Concept within circular geometry |
| 6 | Square Module | Grid-based modular construction |
| 7 | Arc Typography | Text along curved paths |
| 8 | Experimental Type | Custom/modified letterforms as identity |
| 9 | Constructivist | Bold geometric asymmetric composition |
| 10 | Linear Symbol | Consistent-weight line work |
| 11 | Bold Black Mass | Large solid black areas for impact |
| 12 | Image-Text Combo | Integrated graphic + type lockup |
| 13 | Visual Pun | Single form = two meanings |
| 14 | Repetitive Rhythm | Repeated elements create pattern |
| 15 | Directional Offset | Unexpected rotation/displacement |
| 16 | Symbol System | Implies broader visual language |
| 17 | Minimal Face | Extreme reduction of facial features |
| 18 | Abstract Animal | Geometric animal essence |
| 19 | Product Silhouette | Physical form → abstract mark |
| 20 | Spatial Translation | Architecture → flat symbol |
| 21 | Action Translation | Core behavior → graphic gesture |
| 22 | Emotional Graph | Feeling → geometric form |
| 23 | Initial Deformation | Creative letter restructuring |
| 24 | Wordmark | Pure typographic logo |

---

## Constraints & Rules

### MUST

- Pure black and white only (minor gray acceptable)
- 4×6 grid, 24 logos
- English brand names, 3-10 characters
- Each logo uses a different design method
- Professional studio-quality output
- Deep conceptual thinking (not surface icons)

### MUST NOT

- ❌ Color, gradients, or 3D effects
- ❌ Complex illustrations or cartoons
- ❌ Material textures or lighting
- ❌ Background patterns or decorations
- ❌ Web UI elements (headers, footers)
- ❌ Numbering or labels under logos
- ❌ Copyright text or watermarks
- ❌ Simply drawing the subject as an icon

---

## Design Reference (for quality benchmarking)

| Designer | What to Reference |
| --- | --- |
| Paul Rand | Visual puns, wit in simplicity |
| Otl Aicher | Symbol systems, functional design |
| Chermayeff & Geismar | Extreme reduction, iconic marks |
| Lance Wyman | Geometric identity, cultural symbols |
| Josef Müller-Brockmann | Grid systems, rational order |

---

## Variant Prompts

### A: Color Exploration

```
Based on logo #[N], generate 6 color variants: monochrome, duotone, gradient, inverted, warm palette, cool palette. 2×3 grid, label HEX values.

```

### B: Detail Refinement

```
Based on logo #[N], generate 9 micro-variations: bolder, thinner, rounded, sharper, wider, narrower, different font, icon-dominant, type-dominant. 3×3 grid.

```

### C: Application Mockup

```
Based on logo #[N], show on: business card, letterhead, t-shirt, tote bag, app icon, favicon. 2×3 grid, photorealistic mockups.

```

### D: Full Identity System

```
Based on logo #[N], design complete brand identity: logo versions, clear space, color palette, typography, pattern, icon set. Single page layout.

```

---

## Example Invocation

**User**: "帮我设计一个海岛公共艺术节的 logo 探索"

**Agent Response**:

1. Acknowledge theme: Island Public Art Festival
2. Perform 9-dimension analysis (brief summary to user)
3. Generate 24-logo exploration board
4. Present with quality assessment
5. Offer variant options

---

## Notes for Agent Integration

- This skill requires access to an image generation tool (e.g., `generate_image`, DALL·E API, Midjourney API)
- The prompt may need adaptation based on the specific image model used
- If the image model has a character limit, use the shorter English prompt from `prompts/prompt_en.md`
- The 9-dimension analysis can be done silently (internal reasoning) or shared with user
- Always present the variant options after initial generation

