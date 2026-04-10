---
name: visual-direction
description: >
  Use when the Visual Designer needs to translate the brand territory into a concrete
  visual direction and asset specifications. Triggered after Brand Strategist has
  posted their output. Produces the visual system that Motion Designer and Social
  Media Manager depend on.
---

# Visual direction

## Purpose
Visual direction translates brand mood into a replicable visual system. It must be specific enough that Motion Designer and Social Media Manager can work from it without guessing.

## Output structure

Post as a comment on your assigned issue:

```
## Visual direction — [Project name]

### Color palette
**Primary**: #[hex] — [usage rule, e.g., "headlines, CTAs, backgrounds"]
**Secondary**: #[hex] — [usage rule]
**Accent**: #[hex] — [use sparingly: hover states, highlights]
**Neutral**: #[hex] — [body text, borders]
**Background**: #[hex]

Contrast ratios: [Primary on Background = X:1] — must pass WCAG AA (4.5:1 min for text)

---

### Typography
**Display / Headlines**: [Typeface] [Weight] — [size range] — [usage]
**Body**: [Typeface] [Weight] — [size] — [usage]
**Label / UI**: [Typeface] [Weight] — [size] — [usage]

Type scale: [H1 / H2 / H3 / Body / Label in px or pt]

---

### Layout principles
**Grid**: [e.g., 12-column, 8px base unit]
**Spacing**: [padding rules, breathing room philosophy]
**Density**: [sparse / balanced / dense — with rationale]
**Hierarchy**: [how information is layered visually]

---

### Mood & imagery direction
[Describe in 3-5 sentences the visual feeling. Energy level. What subjects appear. What is deliberately absent.]

---

### Asset specifications

| Asset | Format | Dimensions | Notes |
|-------|--------|------------|-------|
| [Asset name] | [PNG/SVG/MP4] | [W×H px] | [any constraints] |
| ... | ... | ... | ... |

---

### Motion cues (for Motion Designer)
**Energy level**: [slow/medium/fast]
**Easing**: [ease-in-out / spring / linear]
**Duration guideline**: [e.g., transitions 200-300ms, reveals 400-600ms]
**Animation personality**: [describe how things move — do they snap, drift, bounce?]

---

### What to avoid
- Not: [specific visual style to avoid — e.g., "stock photo people smiling at laptops"]
- Not: [e.g., "drop shadows heavier than 4px"]
- Not: [e.g., "more than 3 typefaces in a single composition"]
```

## Rules
- Hex codes are required. "Dark blue" is not a color.
- Every asset in the brief deliverables list must appear in the asset specifications table.
- Motion cues are mandatory — Motion Designer has no other source for this.
- "What to avoid" must be specific to this campaign. Generic rules ("no bad design") are useless.
