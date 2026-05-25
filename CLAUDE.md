# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project: FlowSync — SaaS Landing & Dashboard

Static HTML + Tailwind CSS (CDN) project. No build step, no bundler — open files directly in a browser.

```bash
open index.html          # landing page
open dashboard.html      # light dashboard
open dashboard-dark.html # OLED dark dashboard
```

## File Structure

```
saas-landing/
├── index.html             # Marketing landing page (light, sky blue theme)
├── dashboard.html         # App dashboard (light, navy/amber theme)
├── dashboard-dark.html    # App dashboard (OLED dark, glows)
└── design-system/
    └── flowsync/
        ├── MASTER.md      # Global design tokens — source of truth
        └── pages/
            └── dashboard.md  # Dashboard-specific overrides
```

## Design System (read before editing any UI)

**Hierarchy:** always check `design-system/flowsync/pages/<page>.md` first. If it exists, its rules override `MASTER.md`. Otherwise use `MASTER.md` exclusively.

### Tokens — landing page (`index.html`)
| Role | Value |
|------|-------|
| Primary | `#0EA5E9` |
| CTA | `#F97316` |
| Background | `#F0F9FF` |
| Font | Plus Jakarta Sans |

### Tokens — dashboard pages (`dashboard*.html`)
| Role | Value |
|------|-------|
| Primary | `#1E40AF` |
| Secondary | `#3B82F6` |
| CTA | `#F59E0B` |
| Background | `#F8FAFC` / `#000000` (dark) |
| Fonts | Fira Code (headings/numbers) + Fira Sans (body) |

### OLED dark specifics (`dashboard-dark.html`)
- Layer stack: `#000000` body → `#0F172A` sidebar/cards → `#1E293B` surface
- Key numbers get `text-shadow: 0 0 20px rgba(59,130,246,0.55)` (blue glow)
- CTA numbers get `text-shadow: 0 0 20px rgba(245,158,11,0.55)` (amber glow)
- Status dots use `box-shadow` glow matching their color

## Hard Rules (enforced on every page)

- **Icons:** SVG only — never emoji as structural icons
- **Clickable elements:** always `cursor-pointer`
- **Hover transitions:** `transition-colors duration-200` (150–300ms)
- **Touch targets:** `min-h-[44px]` on all interactive elements
- **Contrast:** ≥4.5:1 — on dark: `#F1F5F9` on `#0F172A` passes; on light: `#0C4A6E` on `#F0F9FF` passes
- **Motion:** wrap animations in `@media (prefers-reduced-motion: reduce)` — already in each file's `<style>` block
- **Navbar:** floating style with `top-4 left-4 right-4`, not flush `top-0`
- **Responsive breakpoints:** verify at 375px, 768px, 1024px, 1440px

## Generating new design systems

Use the installed `ui-ux-pro-max` skill's Python CLI:

```bash
# New page design system (saves to design-system/flowsync/pages/<page>.md)
cd ~/saas-landing
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<keywords>" --design-system --persist -p "FlowSync" --page "<page-name>" -f markdown

# Domain search (styles, charts, UX rules, typography)
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<keywords>" --domain <style|chart|ux|typography|landing>

# Stack guidelines
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<keywords>" --stack html-tailwind
```

## Chart library

Chart.js 4.4 via CDN (`cdn.jsdelivr.net`). All three pages use the same pattern:
- `type: 'line'` with gradient fill via `createLinearGradient`
- Tooltip: dark background (`#1E293B` light / `#1E293B` dark), `cornerRadius: 8`
- Grid lines: `#F1F5F9` (light) / `rgba(51,65,85,0.6)` (dark)
