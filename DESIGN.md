# Tidy mate design system

Direction: **Option B, sticker press**. White ground, cobalt, black outlines, chunky offset shadows that physically press in, bubbles as a quiet ambient layer.

- Code (source of truth): [`tokens.css`](tokens.css)
- Figma mirror: https://www.figma.com/design/xrpk1BoEgPk798w8rGSYIT

## Two layers

| Layer | Example | Rule |
|---|---|---|
| Primitive (a raw value) | `--cobalt-600: #3647F5` | Never used in a component |
| Semantic (a job) | `--color-primary-main: var(--cobalt-600)` | The only thing components use |

Changing the brand blue means editing one primitive. Changing what "primary" means means editing one alias.

## Colour

Role names follow how **MUI** (a popular React component library) names its palette: *main*, *dark*, *light*, and separate *text*, *background* and *divider* groups. This is a naming convention we borrowed; MUI itself is not used.

| Token | Value | Job |
|---|---|---|
| `primary-main` / `dark` / `edge` / `light` | cobalt 600 / 700 / 800 / 50 | Actions, hover, button lip, soft fills |
| `secondary-main` | yellow 300 | Stickers: streak, sheet titles |
| `warning-main` / `light` | red 600 / 50 | Overdue, destructive |
| `text-primary` / `secondary` / `placeholder` / `inverse` | neutral 950 / 600 / 500, white | Text |
| `background-default` / `paper` / `subtle` | white, white, neutral 50 | Surfaces |
| `divider`, `control-off` | neutral 200 / 300 | Lines, switched-off controls |
| `action-main` / `hover` | neutral 950 / 900 | Solid dark fills |
| `avatar-1` to `6` | cobalt, orange, pink, green, teal, purple | One per housemate (six, the house limit) |

## Type, space, radius

- **Display:** Bricolage Grotesque. **Body:** the phone's system font.
- **Sizes:** display 34, title 26, heading 22, subheading 17, body 16, small 14.5, label 14, caption 13.5, micro 12.
- **Space:** 4, 8, 12, 16, 20, 24 (`--space-1` to `6`).
- **Radius:** sm 10, md 14, lg 16, xl 18, 2xl 26, pill.

## Shadow and motion

Shadows are solid offsets with no blur (`press-primary`, `press-ink`, `card`, `chip`, `sticker`). On press, the control moves down by the shadow depth (`--lift`, 3px) in `--motion-press` (90ms). Easing is `--motion-ease-out`. All motion stops under "reduce motion".

## Components

Documented the way **shadcn/ui** documents components (name, anatomy, variants, states). shadcn itself is not used.

| Component | Anatomy | Variants | States |
|---|---|---|---|
| Button `.btn` | label, optional icon, lip | primary (default), `line`, `blue`, `danger` | hover, pressed, focus, disabled (no visual style yet) |
| Chip `.chip` | label, optional icon or remove | choice, removable, date | pressed, `aria-pressed`, focus |
| Input `.text` | label, field, error text | single line | placeholder, focus, error |
| Chore row `.row` | icon tile, avatar, title, meta, tick | normal, overdue | hover, ticking, leaving |
| Card `.card` | ink outline, offset shadow | list, padded `.pad` | none |
| Sheet `.sheet` | grab bar, sticker title, close, body | new chore, chore, invite, done | open, closing by backdrop or Escape |
| Toast `#toast` | message, optional undo | info, undo | shown for 5 seconds |
| Tab bar `nav` | icon, label | three tabs | current, pressed |
| Switch `.switch` | label, hint, track | one | on, off |
| Streak sticker `.streak` | flame, count | active, `zero` | none |
| Avatar `.av` | initial on colour | six colours | none |
| Pass my turn (button in the chore sheet, and the "passed on" sheet) | swap icon, label naming the next person; confirmation with Tell and Undo | button, confirmation sheet | pressed |

## Rules

1. Components use semantic tokens only. No literal colours.
2. A new value gets a token before it is used.
3. Same names in code and Figma: `--color-primary-main` is `color/primary/main`.
4. One full-width primary action per screen.

## Known debt

- Some one-off sizes are still literal (for example 6, 10, 14 and 18px spacing, and a few type sizes). Spacing steps cover 4, 8, 12, 16, 20 and 24.
- Figma has variables and shadow styles, **not yet components**. Motion tokens live only in code.
- No style guide page, and the disabled button has no visual style.
