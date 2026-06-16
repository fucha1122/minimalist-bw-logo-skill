# 🖤 极简黑白 Logo 方案探索 Skill

> **[English](README.md)** | **[中文文档](README_ZH.md)**

<p align="center">
  <img src="assets/banner-preview.png" alt="极简黑白 Logo Skill 展示" width="800">
</p>

<p align="center">
  <strong>AI 提示词技能：生成极简黑白 Logo 方案探索板</strong>
</p>

<p align="center">
  <a href="#-快速开始">快速开始</a> •
  <a href="#-功能特点">功能特点</a> •
  <a href="#-使用方式">使用方式</a> •
  <a href="#-示例">示例</a> •
  <a href="#-参考资料">参考资料</a> •
  <a href="#-贡献指南">贡献指南</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/版本-1.0.0-black" alt="Version">
  <img src="https://img.shields.io/badge/许可证-MIT-blue" alt="License">
  <img src="https://img.shields.io/badge/AI工具-Midjourney%20|%20DALL·E%20|%20SD-green" alt="Compatible">
  <a href="README.md"><img src="https://img.shields.io/badge/language-EN%20|%20中文-orange" alt="Language"></a>
</p>

---

## 📖 简介

一个结构化的 AI 提示词技能，可在单张画面中生成 **24 个独特的极简黑白 Logo 概念**——模拟世界顶级平面设计工作室的品牌标识探索输出（logo archive / minimalist identity exploration board）。

适用于：
- 🏢 品牌设计师探索 Logo 方向
- 🎨 创意工作室提案展示
- 📋 客户审阅多方案比较
- 🤖 AI 辅助设计工作流

## ✨ 功能特点

| 功能 | 说明 |
|------|------|
| **24 种 Logo 变体** | 每张探索板生成 24 个不同方向的 Logo |
| **深度主题分析** | 9 维度框架深入理解任意主题 |
| **24 种设计方法** | 完整的设计方法论库 |
| **严格风格控制** | 纯黑白，无装饰，无噪音 |
| **自动品牌命名** | 生成 3-10 个字母的英文品牌名 |
| **大师级品质** | 参考 Paul Rand、Otl Aicher、Chermayeff & Geismar |
| **通用主题适配** | 适用于品牌、产品、空间、活动、概念 |

## 🚀 快速开始

### 1. 复制提示词

选择语言版本：
- English: [`prompts/prompt_en.md`](prompts/prompt_en.md)
- 中文: [`prompts/prompt_zh.md`](prompts/prompt_zh.md)

### 2. 替换主题

```
将【输入任意主题】替换为你的主题，例如：
- "城市屋顶农场 / Urban Rooftop Farm"
- "AI 音乐工作室 / AI Music Studio"
- "儿童科学博物馆 / Children's Science Museum"
```

### 3. 粘贴到 AI 图像生成工具

已测试并优化的工具：
- **Midjourney**（v5+, v6）
- **DALL·E 3**（ChatGPT / API）
- **Stable Diffusion**（SDXL+）
- **Ideogram**
- **Leonardo AI**

## 📁 仓库结构

```
minimalist-bw-logo-skill/
├── README.md                    # 英文文档
├── README_ZH.md                 # 中文文档（本文件）
├── LICENSE                      # MIT 许可证
├── CHANGELOG.md                 # 版本历史
├── CONTRIBUTING.md              # 贡献指南
├── skill.md                     # 🔑 Agent 可加载的核心指令文件
├── prompts/
│   ├── prompt_en.md             # 英文完整提示词
│   ├── prompt_zh.md             # 中文完整提示词
│   └── prompt_variants.md       # 变体提示词（配色、深化、Mockup）
├── docs/
│   ├── design-methodology.md    # 24 种设计方法详解
│   ├── theme-analysis.md        # 主题深度分析框架
│   ├── naming-rules.md          # 品牌命名规则
│   ├── quality-checklist.md     # 输出质量标准
│   ├── tool-settings.md         # AI 工具参数指南
│   └── skill-full-reference.md  # 完整 Skill 参考文档
├── examples/
│   ├── example-art-festival.md  # 示例：海岛公共艺术节
│   ├── example-coffee-brand.md  # 示例：精品咖啡品牌
│   └── example-tech-startup.md  # 示例：科技初创公司
└── assets/
    └── banner-preview.png       # 仓库 Banner 图片
```

## 📋 使用方式

### 基础用法

将 `【主题】` 占位符替换为你想要的主题：

```markdown
主题: 可持续时尚品牌 / Sustainable Fashion Brand
```

### 进阶：变体工作流

生成初始 24-Logo 探索板后，可继续：

| 变体 | 用途 | 提示词 |
|------|------|--------|
| **配色探索** | 为选中的 Logo 添加配色方案 | 见 `prompts/prompt_variants.md#color` |
| **细节深化** | 单个 Logo 的 9 种微调变体 | 见 `prompts/prompt_variants.md#refine` |
| **应用 Mockup** | 品牌物料上的实际效果展示 | 见 `prompts/prompt_variants.md#mockup` |
| **全套 VI** | 扩展为完整品牌识别系统 | 见 `prompts/prompt_variants.md#identity` |

### 各工具推荐设置

| 工具 | 推荐参数 |
|------|---------|
| Midjourney | `--ar 3:4 --s 200 --style raw` |
| DALL·E 3 | 尺寸: 1024×1792, 质量: HD |
| Stable Diffusion | Steps: 30+, CFG: 7-9, 尺寸: 768×1024+ |
| Ideogram | 风格: Design, 比例: 3:4 |
| Flux | Guidance: 3.5-5, 尺寸: 768×1024 |

> 完整参数指南：[`docs/tool-settings.md`](docs/tool-settings.md)

## 🎯 示例

### 海岛公共艺术节 / Island Public Art Festival

**主题分析：**
- 功能：文化聚会、艺术展览
- 情感：自由、创意、海洋感、社区归属
- 结构：岛屿 + 艺术 + 公共空间
- 象征：海浪、地平线、创意表达

> 完整示例：[`examples/example-art-festival.md`](examples/example-art-festival.md)

### 精品咖啡订阅 / Craft Coffee Subscription

**主题分析：**
- 功能：精品咖啡配送、产地发现、家庭冲泡仪式
- 情感：期待感、温暖、发现、精致
- 结构：咖啡豆（种子、双半球）、杯（容器）、水滴（重力、流动）
- 象征：炼金术（原料转化）、日常仪式、旅程（产地到杯中）

> 完整示例：[`examples/example-coffee-brand.md`](examples/example-coffee-brand.md)

### AI 数据分析平台 / AI Data Analytics

**主题分析：**
- 功能：数据处理、模式识别、洞察生成、决策支持
- 情感：清晰、自信、赋能、智识激发
- 结构：网络（节点+边）、层次（数据→洞察）、仪表盘（网格）
- 象征：透镜（看清本质）、网络（连接）、火花（顿悟时刻）

> 完整示例：[`examples/example-tech-startup.md`](examples/example-tech-startup.md)

## 🏛️ 参考资料

### 设计大师与工作室

| 大师 | 贡献 | 代表作品 |
|------|------|---------|
| [Paul Rand](https://www.paulrand.design/) | 视觉双关、简约中的智慧 | IBM, ABC, UPS |
| [Otl Aicher](https://en.wikipedia.org/wiki/Otl_Aicher) | 符号系统、功能性设计 | 1972 慕尼黑奥运会 |
| [Chermayeff & Geismar](https://www.cgstudionyc.com/) | 极致概括、标志性符号 | NBC, Chase, PBS |
| [Lance Wyman](https://www.lancewyman.com/) | 几何识别、文化符号 | 1968 墨西哥奥运会 |
| [Josef Müller-Brockmann](https://en.wikipedia.org/wiki/Josef_M%C3%BCller-Brockmann) | 网格系统、理性秩序 | Musica Viva 海报 |

### 推荐书籍

- *Logo Modernism* — Jens Müller（Taschen, 2015）
- *Marks of Excellence* — Per Mollerup（Phaidon, 2013）
- *Symbol* — Angus Hyland & Steven Bateman（Laurence King, 2011）
- *Grid Systems in Graphic Design* — Josef Müller-Brockmann（1981）
- *Paul Rand: A Designer's Art* — Paul Rand（1985）
- *Identity Designed* — David Airey（2019）
- *Logo Design Love* — David Airey（2014）

### 在线资源

- [Logo Archive](https://www.logoarchive.org/) — 精选古典与现代 Logo
- [Brand New](https://www.underconsideration.com/brandnew/) — 品牌识别评论
- [Logolounge](https://www.logolounge.com/) — Logo 趋势与合集
- [Fonts In Use](https://fontsinuse.com/) — 真实设计中的字体应用
- [It's Nice That](https://www.itsnicethat.com/) — 创意灵感

## 🤝 贡献指南

欢迎贡献！步骤如下：

1. **Fork** 本仓库
2. **创建**功能分支（`git checkout -b feature/new-method`）
3. **添加**你的贡献：
   - 新设计方法 → `docs/design-methodology.md`
   - 新示例 → `examples/`
   - 工具优化 → `docs/tool-settings.md`
   - 提示词改进 → `prompts/`
4. **提交**清晰的 Commit 信息
5. **发起** Pull Request

### 贡献方向

- [ ] 增加更多设计方法示例及视觉参考
- [ ] 优化特定 AI 工具的提示词（Flux, Ideogram 2.0）
- [ ] 添加行业专属变体（科技、餐饮、时尚、教育等）
- [ ] 创建基于 Web 的提示词生成器
- [ ] 添加完整品牌识别的 Prompt 链式工作流

## 📄 许可证

本项目基于 **MIT 许可证** 开源 — 详见 [LICENSE](LICENSE) 文件。

## ⭐ 支持项目

如果这个 Skill 对你的设计工作有帮助，欢迎给一个 ⭐！

---

<p align="center">
  Made with 🖤 为设计社区而生
</p>
