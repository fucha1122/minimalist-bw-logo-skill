# Quality Checklist — Output Standards

Use this checklist to evaluate generated logo exploration boards.

---

## ✅ Pass Criteria

A board passes if ALL of the following are met:

### Layout & Structure
- [ ] 4 columns × 6 rows grid (approximately)
- [ ] 24 distinct logos visible
- [ ] Each logo independently centered in its cell
- [ ] Generous whitespace between logos
- [ ] No overlapping elements
- [ ] Pure white background

### Style & Color
- [ ] Pure black and white only (minor gray acceptable)
- [ ] No color whatsoever
- [ ] No gradients (except very subtle gray)
- [ ] No shadows or depth effects
- [ ] No 3D rendering
- [ ] No material textures or lighting

### Design Quality
- [ ] Each logo has a distinct design direction
- [ ] Variety of methods used (not all the same approach)
- [ ] Professional, studio-quality execution
- [ ] Clean, crisp edges
- [ ] Balanced positive/negative space
- [ ] Clever conceptual thinking visible

### Typography
- [ ] All text in English
- [ ] All text clearly legible
- [ ] No gibberish or random characters
- [ ] Brand names are 3-10 characters
- [ ] Font choices feel intentional and varied
- [ ] No typos or misspellings

### Conceptual Depth
- [ ] Logos show understanding of the theme (not just surface icons)
- [ ] Multiple interpretation layers visible
- [ ] Some logos use metaphor or abstraction
- [ ] Not merely depicting the subject literally
- [ ] Feels like a professional design exploration

### Forbidden Elements (must be ABSENT)
- [ ] ❌ No complex illustrations
- [ ] ❌ No cartoon characters
- [ ] ❌ No 3D rendering
- [ ] ❌ No color decorations
- [ ] ❌ No background textures or patterns
- [ ] ❌ No web UI elements (headers, footers)
- [ ] ❌ No numbering or labels under logos
- [ ] ❌ No copyright text or watermarks
- [ ] ❌ No mockup presentations
- [ ] ❌ No photographic elements

---

## ⚠️ Common Issues & Fixes

| Issue | Severity | Fix |
|-------|----------|-----|
| Some color appearing | High | Regenerate with stronger B&W enforcement |
| Text is gibberish | High | Use tool with better text rendering (Ideogram/Flux) |
| Fewer than 24 logos | Medium | Add explicit count: "exactly 24 logos" |
| Grid is uneven | Low | Acceptable if all logos visible and separated |
| Some logos too similar | Medium | Add "each logo explores a completely different direction" |
| Too illustrative | High | Add "vector, flat, graphic design, not illustration" |
| Shadowed/3D elements | High | Add to negative prompt / add "flat, 2D, no depth" |
| Background not white | Medium | Add "pure white #FFFFFF background" |

---

## 🏆 Excellence Criteria (bonus)

Goes beyond passing — marks exceptional output:

- [ ] At least 5 different design methods clearly visible
- [ ] Negative space is used cleverly in at least 2 logos
- [ ] Typography shows range (serif, sans, experimental)
- [ ] Visual puns or double-meanings present
- [ ] Every logo could plausibly work as a real brand mark
- [ ] The board tells a coherent "story" of exploration
- [ ] At least one logo surprises or delights

---

## 📊 Scoring Rubric

For systematic evaluation:

| Category | Weight | Score (1-5) |
|----------|--------|-------------|
| Layout accuracy | 15% | |
| B&W purity | 15% | |
| Design variety | 20% | |
| Conceptual depth | 25% | |
| Typography quality | 15% | |
| Overall impression | 10% | |
| **Total** | **100%** | |

**Interpretation**:
- 4.5-5.0: Exceptional — ready for client presentation
- 3.5-4.4: Good — minor regeneration may improve
- 2.5-3.4: Acceptable — usable but could be stronger
- Below 2.5: Regenerate with adjusted prompt
