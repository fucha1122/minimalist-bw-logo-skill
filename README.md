# 🖤 Minimalist B&W Logo Exploration Skill

> **[English](README.md)** | **[中文文档](README_ZH.md)**

<p align="center">
  <img src="assets/banner-preview.png" alt="Minimalist B&W Logo Skill Banner" width="800">
</p>

<p align="center">
  <strong>AI Prompt Skill for generating minimalist black & white logo exploration boards</strong>
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-features">Features</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-examples">Examples</a> •
  <a href="#-references">References</a> •
  <a href="#-contributing">Contributing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-black" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License">
  <img src="https://img.shields.io/badge/AI_Tools-Midjourney%20|%20DALL·E%20|%20SD-green" alt="Compatible">
  <a href="README_ZH.md"><img src="https://img.shields.io/badge/language-EN%20|%20中文-orange" alt="Language"></a>
</p>

---

## 📖 Overview

A structured AI prompt skill that generates **24 unique minimalist black & white logo concepts** on a single exploration board — simulating the output of a world-class graphic design studio's identity archive.

This skill is designed for:
- 🏢 Brand designers exploring identity directions
- 🎨 Creative studios presenting concept variations
- 📋 Clients reviewing logo options in a unified format
- 🤖 AI-assisted design workflows

## ✨ Features

| Feature | Description |
|---------|-------------|
| **24 Logo Variants** | Each board generates 24 distinct logo directions |
| **Deep Theme Analysis** | 9-dimension framework for understanding any subject |
| **24 Design Methods** | Comprehensive methodology library |
| **Strict Style Control** | Pure B&W, no decorations, no noise |
| **Auto Brand Naming** | Generates 3-10 character English brand names |
| **Master-Level Quality** | References Paul Rand, Otl Aicher, Chermayeff & Geismar |
| **Universal Themes** | Works for brands, products, spaces, events, concepts |

## 🚀 Quick Start

### 1. Copy the prompt

Choose your language:
- English: [`prompts/prompt_en.md`](prompts/prompt_en.md)
- 中文: [`prompts/prompt_zh.md`](prompts/prompt_zh.md)

### 2. Replace the theme

```
Replace【输入任意主题】with your topic, e.g.:
- "Urban Rooftop Farm"
- "AI Music Studio"
- "Children's Science Museum"
```

### 3. Paste into your AI image tool

Tested and optimized for:
- **Midjourney** (v5+, v6)
- **DALL·E 3** (ChatGPT / API)
- **Stable Diffusion** (SDXL+)
- **Ideogram**
- **Leonardo AI**

## 📁 Repository Structure

```
minimalist-bw-logo-skill/
├── README.md                    # This file
├── README_ZH.md                 # 中文文档
├── LICENSE                      # MIT License
├── CHANGELOG.md                 # Version history
├── prompts/
│   ├── prompt_en.md             # Full English prompt
│   ├── prompt_zh.md             # Full Chinese prompt
│   └── prompt_variants.md      # Variant prompts (color, deep-dive, mockup)
├── docs/
│   ├── design-methodology.md   # 24 design methods explained
│   ├── theme-analysis.md       # Deep theme understanding framework
│   ├── naming-rules.md         # Brand naming conventions
│   ├── quality-checklist.md    # Output quality standards
│   └── tool-settings.md       # AI tool specific parameters
├── examples/
│   ├── example-art-festival.md # Example: Island Public Art Festival
│   ├── example-coffee-brand.md # Example: Craft Coffee Brand
│   └── example-tech-startup.md # Example: Tech Startup
├── assets/
│   └── banner-preview.png      # Repo banner image
└── .github/
    └── ISSUE_TEMPLATE.md       # Issue template
```

## 📋 Usage

### Basic Usage

Simply replace the `【主题】` placeholder with your desired theme:

```markdown
主题: Sustainable Fashion Brand / 可持续时尚品牌
```

### Advanced: Variant Workflows

After generating the initial 24-logo board:

| Variant | Purpose | Prompt |
|---------|---------|--------|
| **Color Exploration** | Add color to selected logos | See `prompts/prompt_variants.md#color` |
| **Detail Refinement** | 9 micro-variations of one logo | See `prompts/prompt_variants.md#refine` |
| **Application Mockup** | Brand identity on real objects | See `prompts/prompt_variants.md#mockup` |

### Tool-Specific Settings

| Tool | Recommended Settings |
|------|---------------------|
| Midjourney | `--ar 3:4 --s 200 --style raw` |
| DALL·E 3 | Size: 1024×1792, Quality: HD |
| Stable Diffusion | Steps: 30+, CFG: 7-9, Size: 768×1024+ |

> Full parameter guide: [`docs/tool-settings.md`](docs/tool-settings.md)

## 🎯 Examples

### Island Public Art Festival / 海岛公共艺术节

**Theme Analysis:**
- Function: Cultural gathering, art exhibition
- Emotion: Free, creative, oceanic, communal
- Structure: Island + Art + Public space
- Symbolism: Waves, horizons, creative expression

> See full example: [`examples/example-art-festival.md`](examples/example-art-festival.md)

## 🏛️ References

### Design Masters & Studios

| Master | Contribution | Key Works |
|--------|-------------|-----------|
| [Paul Rand](https://www.paulrand.design/) | Visual puns, wit in simplicity | IBM, ABC, UPS |
| [Otl Aicher](https://en.wikipedia.org/wiki/Otl_Aicher) | Symbol systems, functional design | Munich Olympics 1972 |
| [Chermayeff & Geismar](https://www.cgstudionyc.com/) | Extreme reduction, iconic marks | NBC, Chase, PBS |
| [Lance Wyman](https://www.lancewyman.com/) | Geometric identity, cultural symbols | Mexico Olympics 1968 |
| [Josef Müller-Brockmann](https://en.wikipedia.org/wiki/Josef_M%C3%BCller-Brockmann) | Grid systems, rational order | Musica Viva posters |

### Recommended Reading

- *Logo Modernism* — Jens Müller (Taschen, 2015)
- *Marks of Excellence* — Per Mollerup (Phaidon, 2013)
- *Symbol* — Angus Hyland & Steven Bateman (Laurence King, 2011)
- *Grid Systems in Graphic Design* — Josef Müller-Brockmann (1981)
- *Paul Rand: A Designer's Art* — Paul Rand (1985)
- *Identity Designed* — David Airey (2019)
- *Logo Design Love* — David Airey (2014)

### Online Resources

- [Logo Archive](https://www.logoarchive.org/) — Curated vintage & modern logos
- [Brand New (Under Consideration)](https://www.underconsideration.com/brandnew/) — Brand identity reviews
- [Logolounge](https://www.logolounge.com/) — Logo trends & collections
- [Fonts In Use](https://fontsinuse.com/) — Typography in real-world design
- [It's Nice That](https://www.itsnicethat.com/) — Creative inspiration

## 🤝 Contributing

Contributions are welcome! Here's how:

1. **Fork** this repo
2. **Create** a feature branch (`git checkout -b feature/new-method`)
3. **Add** your contribution:
   - New design methods → `docs/design-methodology.md`
   - New examples → `examples/`
   - Tool optimizations → `docs/tool-settings.md`
   - Bug fixes or prompt improvements → `prompts/`
4. **Commit** with clear messages
5. **Submit** a Pull Request

### Contribution Ideas

- [ ] Add more design method examples with visual references
- [ ] Optimize prompts for specific AI tools (Flux, Ideogram 2.0)
- [ ] Add industry-specific variants (tech, F&B, fashion, etc.)
- [ ] Create a web-based prompt builder
- [ ] Add prompt chaining workflows for full brand identity

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## ⭐ Star History

If this skill helps your design workflow, consider giving it a ⭐!

---

<p align="center">
  Made with 🖤 for the design community
</p>
