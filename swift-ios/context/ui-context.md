# UI Context — Design System

Machine-readable design system: tokens, theme, and the living component registry.
`context/ui-rules.md` says how to use these values; this file IS the values. Lock this
before the first UI build is built — retrofitting a design system is how features get
rebuilt (lesson learned from previous projects). This is the primary design reference
for the app.

## Theme

- Mode: **light + dark, both** (default follows system; user can override via
  `.preferredColorScheme`). One set of semantic colours; each resolves per appearance.
- Engine: **SwiftUI** with asset-catalog colour sets (an `Any` + `Dark` appearance per
  colour) in `App/Resources/Assets.xcassets`. Theme is defined once in `Core/Theme/`
  (`Tokens.swift` for raw scales and colour tokens, `Typography.swift` for fonts,
  `Theme.swift` for the semantic roles) and read everywhere through
  `@Environment(\.theme)`, injected once in `RootView`.
- Personality: clean, modern, content-first; generous spacing; rounded corners;
  restrained color with one accent. Native iOS: system navigation, sheets and controls,
  styled only through tokens.

## Tokens

Single source of truth. Raw colour values live only in the asset catalog; raw scales live
in `Core/Theme/Tokens.swift`; views read the semantic roles on `Theme` and never restate
a value.

Colour sets (`App/Resources/Assets.xcassets/Colors/`) — the ONLY place colour literals live:

| Colour set | Light | Dark |
| --- | --- | --- |
| `Accent` | `#4F46E5` | `#4F46E5` |
| `OnAccent` | `#FFFFFF` | `#FFFFFF` |
| `Surface` | `#FFFFFF` | `#0E0E11` |
| `SurfaceRaised` | `#F3F4F6` | `#17171C` |
| `OnSurface` | `#111114` | `#F3F4F6` |
| `Muted` | `#6B7280` | `#9CA3AF` |
| `Border` | `#E5E7EB` | `#26262B` |
| `Success` | `#16A34A` | `#16A34A` |
| `Warning` | `#D97706` | `#D97706` |
| `Error` | `#DC2626` | `#DC2626` |

```swift
// Core/Theme/Tokens.swift — colour tokens and scales (the ONLY place literals live)
import SwiftUI

enum ColorToken {
    static let accent    = Color("Accent")     // indigo — the one accent
    static let onAccent  = Color("OnAccent")
    static let surface   = Color("Surface")
    static let surfaceRaised = Color("SurfaceRaised")
    static let onSurface = Color("OnSurface")
    static let muted     = Color("Muted")
    static let border    = Color("Border")
    // Status (shared across modes)
    static let success   = Color("Success")
    static let warning   = Color("Warning")
    static let error     = Color("Error")
}

// Spacing scale (points)
enum Spacing {
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 12
    static let lg: CGFloat = 16
    static let xl: CGFloat = 24
    static let xxl: CGFloat = 32
    static let xxxl: CGFloat = 48
}

// Corner radii
enum Radius {
    static let sm: CGFloat = 8
    static let md: CGFloat = 12
    static let lg: CGFloat = 16
    static let pill: CGFloat = 999
}

// Font family (bundled in App/Resources and listed under UIAppFonts, if approved)
enum AppFont {
    static let sans = "Inter"
}
```

The palette above is a placeholder until `/prototype design` fills `design.md` §1; the
structure (colour sets → `ColorToken` → `Theme` roles) stays.

### Color usage guide

Views reference the **semantic** `Theme` role, not the raw token.

| Use | `Theme` role |
| --- | --- |
| Screen background | `theme.surface` |
| Primary text / icons | `theme.onSurface` |
| Secondary / muted text | `theme.muted` |
| Primary actions, active tab, links | `theme.accent` / `theme.onAccent` |
| Cards / raised surfaces | `theme.surfaceRaised` |
| Borders / dividers | `theme.border` |
| Error states | `theme.error` |
| Success / warning | `theme.success` / `theme.warning` |

A role that is missing (e.g. a chart series colour) is added as a colour set + `ColorToken`
+ `Theme` role first, so it stays token-driven and resolves in light and dark.

## Typography scale

Defined once in `Core/Theme/Typography.swift` with `Font.custom(_:size:relativeTo:)`, so
every role scales with Dynamic Type; views use `.font(Typography.*)`.

| Role | Size / weight | Scales relative to | Use |
| --- | --- | --- | --- |
| `screenTitle` | 24 / bold | `.title` | screen titles |
| `sectionTitle` | 20 / semibold | `.title3` | section headers, navigation titles |
| `itemTitle` | 16 / semibold | `.headline` | list row titles, card headers |
| `body` | 16 / regular | `.body` | default body text |
| `bodySecondary` | 14 / regular | `.subheadline` | secondary body, descriptions |
| `button` | 14 / semibold | `.subheadline` | button labels |
| `caption` | 12 / regular | `.caption` | captions, metadata, hints |

Font family `Inter` (`AppFont.sans`) applied across every role.

## Spacing & layout

- Scale: `4 / 8 / 12 / 16 / 24 / 32 / 48` (`Spacing.*`). Never hardcode a point gap.
- Screen edge padding: `Spacing.lg` (16). Card padding: `Spacing.lg` (16).
  Section gaps: `Spacing.xl` (24). Form field gaps: `Spacing.md` (12).
- Respect the safe area on every screen. Lists scroll; content never
  overflows horizontally.
- Corner radii from `Radius` (cards `md`, buttons `md`, chips/avatars `pill`).
- Elevation via the raised-surface role and borders, not hand-set shadows.

## States (required)

Anything interactive ships: default, pressed, focused, disabled, loading. Anything
async ships: loading, empty, error, success. Loading prefers skeletons or a centered
progress for first load; inline spinners for actions. Errors render a `Failure`-driven
message + retry; empty states render an explicit empty view (no blank screen).

## View / component registry (living document)

Updated by the build after every new shared component; checked by the build before every
new component; audited by the build and `/review`. Feature-local components that are not reused
live under the feature and need not be registered; anything shared MUST be. One entry
per component:

```markdown
### ComponentName
- Path: `App/Shared/ComponentName.swift` (or `App/Features/<Name>/Presentation/Components/...`)
- Purpose: one line
- Props: the public initializer surface (labelled, typed)
- States handled: default / pressed / disabled / loading (+ async states if applicable)
- Used by: screens/features using it
```

_(empty — first entry added by the first UI build)_

## Invariants

1. No visual value outside this file / `Core/Theme` / the asset catalog. Zero inline
   `Color(red:…)` / `Color(hex:)` / named system colours (`.red`), no magic font sizes, no
   magic spacing — read `Theme` roles and the `Spacing`/`Radius`/`Typography` scales.
2. New tokens are added here (and in `Core/Theme`) first, then used — never
   inline-then-backfill.
3. The registry never goes stale: building a shared component and not registering it fails the
   gates .
4. Both themes stay in lockstep: any token that affects color must resolve correctly in
   light AND dark.
