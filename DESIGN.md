# Design

## Visual Theme

Light, authoritative, restrained. A government system that does not need to look exciting to be trusted. The interface should feel like a well-designed public document: legible, structured, and quietly confident.

## Color Strategy

Restrained with one deliberate accent. The logo green is the only saturated color on the page. It carries ~10% of the surface area: the logo itself, primary action buttons, active indicators, and small dot markers. Everything else is tinted neutral.

### Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#fafaf9` | Page background, warm-tinted white |
| `--surface` | `#ffffff` | Card backgrounds, elevated surfaces |
| `--surface-raised` | `#f5f5f4` | Subtle section alternation |
| `--text-primary` | `#1c1917` | Headings, primary body text |
| `--text-secondary` | `#6b6560` | Captions, descriptions, metadata (≥4.5:1 on `--bg`) |
| `--text-tertiary` | `#a8a29e` | Placeholders, disabled states |
| `--border` | `#e7e5e4` | Dividers, card borders, hairlines |
| `--border-subtle` | `#f5f5f4` | Separators within sections |
| `--accent` | `#16a34a` | Logo green, buttons, active states, dot markers |
| `--accent-dark` | `#15803d` | Hover states |
| `--accent-bg` | `#dcfce7` | Very light green for rare highlight backgrounds |
| `--purple` | `#7c3aed` | Manager role indicator only |
| `--blue` | `#2563eb` | Agent role indicator only |
| `--red` | `#dc2626` | Accountant role indicator only |
| `--green-role` | `#16a34a` | Employee role indicator only |

### Callout Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--callout-tip-bg` | `--surface-raised` | Tip callout background |
| `--callout-tip-border` | `--border` | Tip callout border |
| `--callout-tip-text` | `--text-primary` | Tip callout text |
| `--callout-warn-bg` | `#fefce8` | Warning callout background |
| `--callout-warn-border` | `#fde047` | Warning callout border |
| `--callout-warn-text` | `#854d0e` | Warning callout text |
| `--callout-info-bg` | `#eff6ff` | Info callout background |
| `--callout-info-border` | `#bfdbfe` | Info callout border |
| `--callout-info-text` | `#1e40af` | Info callout text |

### Pipeline Status Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--pipeline-draft` | `--text-tertiary` | Draft step dot/icon |
| `--pipeline-submitted` | `#eab308` | Submitted step dot/icon |
| `--pipeline-review` | `#f59e0b` | Under review step dot/icon |
| `--pipeline-verified` | `#06b6d4` | Verified step dot/icon |
| `--pipeline-accepted` | `#3b82f6` | Accepted step dot/icon |
| `--pipeline-paid` | `--accent` | Paid step dot/icon |
| `--pipeline-rejected` | `--red` | Rejected step dot/icon |

### Rules

- No gradient backgrounds. No gradient text. No glassmorphism.
- Accent green never appears on body text, never on large background areas, never on headings.
- Role colors (purple, blue, red, green-role) are reserved for actor avatars and tags only.
- Every neutral is warm-tinted toward the green hue at very low chroma.

## Typography

| Level | Size | Weight | Line-height | Letter-spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| Display | 3.5rem (56px) | 700 | 1.05 | -0.02em | Hero headline |
| H1 | 2rem (32px) | 600 | 1.2 | -0.01em | Section titles |
| H2 | 1.25rem (20px) | 600 | 1.3 | 0 | Subsection titles |
| Body | 1rem (16px) | 400 | 1.65 | 0 | Paragraphs |
| Body-small | 0.875rem (14px) | 400 | 1.6 | 0 | Descriptions, cards |
| Label | 0.75rem (12px) | 500 | 1.4 | 0.05em | Uppercase tags, captions |
| Mono | 0.8125rem (13px) | 400 | 1.5 | 0 | Code, credentials |

- Font family: `Inter`, system-ui fallback.
- Arabic font: `Readex Pro` (variable font, 200–700 weight). Loaded as `--font-ar`; applied automatically when `dir="rtl"`.
- Hierarchy through weight contrast (400 vs 600 vs 700), not size alone.
- Body line length capped at 65ch.

## Spacing

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 0.25rem (4px) | Icon gaps, inline spacing |
| `--space-2` | 0.5rem (8px) | Tight internal padding |
| `--space-3` | 0.75rem (12px) | Button padding, small gaps |
| `--space-4` | 1rem (16px) | Standard gap |
| `--space-5` | 1.5rem (24px) | Card padding, section internal gap |
| `--space-6` | 2rem (32px) | Medium section spacing |
| `--space-8` | 4rem (64px) | Large section padding |
| `--space-10` | 6rem (96px) | Section vertical rhythm |
| `--space-12` | 8rem (128px) | Hero padding |

- Vary spacing for rhythm. Not every section uses the same vertical padding.
- Avoid nested containers. Most sections use full-width background with a single centered content block.

## Elevation

No shadows on static elements. Shadows appear only on:
- Interactive hover states (subtle 0 2px 8px rgba(0,0,0,0.04))
- Floating elements (language switcher dropdown, mobile sidebar)
- No card elevation — cards are flat with 1px borders.

## Components

### Buttons

| Variant | Background | Text | Border | Radius | Padding |
|---------|------------|------|--------|--------|---------|
| Primary | `--accent` | `#ffffff` | none | 6px | 10px 20px |
| Primary hover | `--accent-dark` | `#ffffff` | none | 6px | 10px 20px |
| Secondary | transparent | `--text-primary` | 1px `--border` | 6px | 10px 20px |
| Secondary hover | `--surface-raised` | `--text-primary` | 1px `--border` | 6px | 10px 20px |

- Border-radius is 6px (not pill-shaped, not fully rounded). Slightly formal.
- No gradient backgrounds on buttons.

### Cards

- Flat. 1px `--border`. `--surface` background. 6px radius.
- Used only when the card is the best affordance. Not the default container.
- Never nested cards.

### Tags / Badges

- Label size (12px), uppercase, 500 weight.
- Actor tags use their role color as background with matching text at higher darkness for contrast.
- Section tags: `--surface-raised` background, `--text-secondary` text, no uppercase, no letter-spacing.

### Language Switcher

- Segmented control: three buttons in a `--surface-raised` container with 1px `--border`.
- Active state: `--accent` background, white text.
- Inactive: transparent, `--text-secondary` text.
- 6px radius on outer container, 4px on inner buttons.

## Motion

- Ease-out with exponential decay: `cubic-bezier(0.16, 1, 0.3, 1)`.
- Hover transitions: 200ms.
- Page load: no entrance animations. Content is present immediately.
- `prefers-reduced-motion`: disable all transitions.

## Layout Rules

- Hero: full-width, `--bg` background, logo centered or left-aligned with headline, no gradient background.
- Features: NOT a grid of identical cards. Use a split layout (text left, feature list right) or a single-column editorial layout with generous spacing between items.
- Actors: horizontal flow or compact list. NOT 4 identical cards with icon + heading + text.
- Stats: no big-number hero metrics. If stats appear, embed them inline as supporting evidence, not as a standalone section.
- Pipeline: keep as a horizontal flow, but simplify styling — no heavy backgrounds per step, just text and small dot markers.
- Footer: minimal, `--text-tertiary` links, no heavy background color.
