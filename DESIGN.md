# Design

A private cinematic keepsake opened at night. Pinned by the owner's reference image (2026-12-20): near-black stage, burgundy light, blurred red hearts, gold script. Use the reference for look and structure only; content and purpose belong to PRODUCT.md.

## Color
| Token | Value | Role |
|---|---|---|
| `--bg` | `#0b0708` | Stage ground |
| `--wine` / `--wine-2` | `#5a0f1e` / `#3a0a14` | Burgundy light, panel tint |
| `--red` / `--red-soft` | `#c4213a` / `#e2384f` | Hearts, done states, seal |
| `--gold` / `--gold-2` | `#d9b77a` / `#f0dcae` | Frames, labels, titles |
| `--gold-dim` / `--gold-faint` | gold at 38% / 16% | Hairlines, dividers |
| `--ink` / `--soft` / `--mute` | `#f1e6d6` / `#b3a193` / `#8a786c` | Text levels |

Strategy: committed dark. Gold carries structure (frames, rules, controls); red is reserved for hearts and achieved states. Glow is part of the pinned world: script titles and the opening name glow; controls glow only on hover.

## Type
- **Pinyon Script**: titles only (name, section titles, closing line, signature). Never for long text.
- **Cinzel**: spaced capitals (letter-spacing .2–.34em) for labels, buttons, counter digits, places, metadata. Minimum 11px.
- **EB Garamond**: reading text; italic for notes, quotes, the question and vouchers.
Self-hosted in `fonts/` (OFL, see `fonts/OFL.txt`).

## Components
- **Gold frame** (`.frame-gold`): 1px gold-dim border, 2–3px radius, gold corner ticks top-left and bottom-right.
- **Panel**: frame + dark burgundy gradient; split (copy + visual) on desktop, stacked on phones.
- **Button** (`.ts-button`): gold outline, Cinzel caps, transparent dark fill; hover adds a soft gold glow.
- **Counter**: four boxed Cinzel digits with faint colons, caps labels below.
- **Icons**: authored line SVGs (`#i-letter`, `#i-photos`, `#i-list`, `#i-ticket`, `#i-wall`, `#i-heart`, `#i-pin`), 1.1–1.3 stroke, gold. No emoji as UI.
- **Gallery**: 3 columns (2 on phones) of photos in a mat with gold border.
- **Voucher**: ticket with dashed stub and punched notches.
- **List check**: outline heart, filled red when achieved.

## Motion
One authored moment: the opening name breathes in gold, the gate dissolves with a blur, hearts rain. Background hearts drift slowly; hero photo breathes. All motion stops under `prefers-reduced-motion`.

## Layout
Max width 1180px, gutters `clamp(16px,4vw,56px)`, section rhythm `clamp(64px,9vw,136px)`. Phone first; breakpoints at 860px and 420px.
