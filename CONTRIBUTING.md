# Contributing to Minimalist B&W Logo Skill

Thank you for your interest in contributing! This document provides guidelines and instructions.

---

## How to Contribute

### 🐛 Bug Reports

If a prompt produces unexpected results:
1. Open an issue with the title: `[Bug] Description`
2. Include:
   - AI tool used (Midjourney v6, DALL·E 3, etc.)
   - Exact prompt used
   - Screenshot of output
   - Expected vs. actual behavior
   - Tool settings/parameters

### 💡 Feature Requests

For new design methods, variants, or improvements:
1. Open an issue with the title: `[Feature] Description`
2. Describe:
   - What the feature would do
   - Why it's valuable
   - Example use case

### 📝 Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Test the prompt with at least 2 different AI tools
5. Commit: `git commit -m "feat: description"`
6. Push: `git push origin feature/your-feature`
7. Open a Pull Request

---

## Contribution Areas

### Adding Design Methods
- File: `docs/design-methodology.md`
- Include: Method name (EN + ZH), approach, key principles, example direction
- Ensure it's genuinely different from existing 24 methods

### Adding Examples
- Directory: `examples/`
- Filename: `example-{theme-slug}.md`
- Include: Full 9-dimension analysis, visual core, sample directions, expected quality

### Improving Prompts
- Directory: `prompts/`
- Test with multiple AI tools before submitting
- Note which tools it was tested with

### Tool Optimization
- File: `docs/tool-settings.md`
- Include: Specific parameters, before/after evidence, tool version

---

## Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new design method (kinetic typography)
fix: improve text clarity in DALL-E prompt
docs: update Midjourney v6.1 parameters
example: add sustainable fashion brand example
chore: update README badges
```

---

## Code of Conduct

- Be respectful and constructive
- Credit original sources and inspirations
- Don't submit copyrighted logo designs as examples
- Focus on educational and creative value

---

## Questions?

Open a Discussion or Issue — we're happy to help!
