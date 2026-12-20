# UI Context — Design System

Machine-readable design system: tokens, theme, and the living component registry.
`context/ui-rules.md` says how to use these values; this file IS the values. Lock this
before the first UI build is built — retrofitting a design system is how features get
rebuilt (lesson learned from previous projects). This is the primary design reference
for the app.

## Theme

- Mode: **light + dark, both** (default follows system; user can override). One
  `ColorScheme` per mode, both built from the same tokens.
- Engine: **Material 3** (`androidx.compose.material3.MaterialTheme`), fed by
  `lightColorScheme(...)` / `darkColorScheme(...)` with explicit token values. Theme is
  defined once in `ui/theme/` (`Theme.kt` for `AppTheme`, `Color.kt` / `Type.kt` /
  `Shape.kt` / `Tokens.kt` for raw values) and referenced everywhere via `MaterialTheme.*`
  plus the `AppSpacing` / `AppRadius` scales. Dynamic color (Material You) is off unless
  `design.md` §1 turns it on.
- Personality: clean, modern, content-first; generous spacing; rounded corners;
  restrained color with one accent. Android-native (Material components, system back,
  edge-to-edge).

## Tokens

Single source of truth. Raw values live in `ui/theme/`; semantic colors
are exposed through the Material 3 `ColorScheme` so composables read
`MaterialTheme.colorScheme.*` and never restate hex.

```kotlin
// ui/theme/Color.kt — raw palette (the ONLY place color literals live)
object AppColors {
    // Brand / accent
    val Accent = Color(0xFF4F46E5) // indigo — the primary role in both schemes
    val OnAccent = Color(0xFFFFFFFF)
    val LightAccentContainer = Color(0xFFE0E7FF)
    val LightOnAccentContainer = Color(0xFF312E81)
    val DarkAccentContainer = Color(0xFF312E81)
    val DarkOnAccentContainer = Color(0xFFE0E7FF)
    // Light
    val LightSurface = Color(0xFFFFFFFF)
    val LightSurfaceRaised = Color(0xFFF3F4F6)
    val LightOnSurface = Color(0xFF111114)
    val LightMuted = Color(0xFF6B7280)
    val LightBorder = Color(0xFFE5E7EB)
    // Dark
    val DarkSurface = Color(0xFF0E0E11)
    val DarkSurfaceRaised = Color(0xFF17171C)
    val DarkOnSurface = Color(0xFFF3F4F6)
    val DarkMuted = Color(0xFF9CA3AF)
    val DarkBorder = Color(0xFF26262B)
    // Status (shared across modes)
    val Success = Color(0xFF16A34A)
    val Warning = Color(0xFFD97706)
    val Error = Color(0xFFDC2626)
}

// ui/theme/Tokens.kt — spacing scale (dp)
object AppSpacing {
    val xs = 4.dp
    val sm = 8.dp
    val md = 12.dp
    val lg = 16.dp
    val xl = 24.dp
    val xxl = 32.dp
    val xxxl = 48.dp
}

// ui/theme/Shape.kt — corner radii, also mapped onto the Material 3 `Shapes`
object AppRadius {
    val sm = 8.dp
    val md = 12.dp
    val lg = 16.dp
    val pill = 999.dp
}

// ui/theme/Type.kt — font family (font files bundled in res/font/)
object AppFonts {
    val sans = FontFamily(
        Font(R.font.inter_regular),
        Font(R.font.inter_semibold, FontWeight.SemiBold),
        Font(R.font.inter_bold, FontWeight.Bold),
    )
}
```

### Color usage guide

Composables reference the **semantic** `ColorScheme` role, not the raw token.

| Use | ColorScheme role (M3) |
| --- | --- |
| Screen background | `surface` |
| Primary text / icons | `onSurface` |
| Secondary / muted text | `onSurfaceVariant` |
| Primary actions, active nav, links | `primary` / `onPrimary` |
| Cards / elevated surfaces | `surfaceContainer` / `surfaceContainerHigh` |
| Borders / dividers | `outlineVariant` |
| Error states | `error` / `onError` |
| Success / warning | extend the theme via a `CompositionLocal` (`LocalAppStatusColors` → `AppStatusColors`) using `AppColors.Success` / `AppColors.Warning` |

### ColorScheme role mapping (every role is set — no M3 baseline defaults)

`lightColorScheme(...)` / `darkColorScheme(...)` in `Theme.kt` set **every** role below from an
`AppColors` token; a role left out falls back to Material's baseline purple and breaks the
one-accent rule (`NavigationBar` indicator, `Switch`, FAB and chips read the container roles).
The values are placeholders until `design.md` §1 is decided; the mapping stays.

| ColorScheme role | Light token | Dark token |
| --- | --- | --- |
| `primary`, `secondary`, `tertiary` | `Accent` | `Accent` |
| `onPrimary`, `onSecondary`, `onTertiary` | `OnAccent` | `OnAccent` |
| `primaryContainer`, `secondaryContainer`, `tertiaryContainer` | `LightAccentContainer` | `DarkAccentContainer` |
| `onPrimaryContainer`, `onSecondaryContainer`, `onTertiaryContainer` | `LightOnAccentContainer` | `DarkOnAccentContainer` |
| `background`, `surface`, `surfaceContainerLowest`, `surfaceContainerLow` | `LightSurface` | `DarkSurface` |
| `surfaceContainer`, `surfaceContainerHigh`, `surfaceContainerHighest`, `surfaceVariant` | `LightSurfaceRaised` | `DarkSurfaceRaised` |
| `onBackground`, `onSurface` | `LightOnSurface` | `DarkOnSurface` |
| `onSurfaceVariant` | `LightMuted` | `DarkMuted` |
| `outline`, `outlineVariant` | `LightBorder` | `DarkBorder` |
| `error` / `onError` | `Error` / `OnAccent` | `Error` / `OnAccent` |

Material 3's scheme does not ship success/warning roles — expose them through a
`CompositionLocal` provided by `AppTheme` so they remain token-driven and theme-aware
(light/dark).

## Typography scale

Defined once as a Material 3 `Typography` in `ui/theme/Type.kt`; composables use
`MaterialTheme.typography.*`. Sizes are `sp` and scale with the OS.

| Role (M3 slot) | Size / weight | Use |
| --- | --- | --- |
| `headlineSmall` | 24 / Bold | screen titles |
| `titleLarge` | 20 / SemiBold | section headers, app bar titles |
| `titleMedium` | 16 / SemiBold | list item titles, card headers |
| `bodyLarge` | 16 / Normal | default body text |
| `bodyMedium` | 14 / Normal | secondary body, descriptions |
| `labelLarge` | 14 / SemiBold | button labels |
| `bodySmall` / `labelSmall` | 12 / Normal | captions, metadata, hints |

Font family `Inter` (`AppFonts.sans`; Regular, SemiBold and Bold files bundled in `res/font/` by
FEAT-01 — every weight the scale uses, no synthesised bold) applied across the `Typography` — a placeholder
until `design.md` §1 Fonts is decided.

## Spacing & layout

- Scale: `4 / 8 / 12 / 16 / 24 / 32 / 48` dp (`AppSpacing.*`). Never hardcode a `dp` gap.
- Screen edge padding: `AppSpacing.lg` (16). Card padding: `AppSpacing.lg` (16).
  Section gaps: `AppSpacing.xl` (24). Form field gaps: `AppSpacing.md` (12).
- Edge-to-edge on every screen; consume `WindowInsets` (system bars, cutout, IME). Lists
  scroll; content never overflows horizontally.
- Corner radii from `AppRadius` (cards `md`, buttons `md`, chips/avatars `pill`).
- Elevation via M3 tonal surfaces (`surfaceContainer*`), not hand-set shadows.

## States (required)

Anything interactive ships: default, pressed, focused, disabled, loading. Anything
async ships: loading, empty, error, success. Loading prefers skeletons or a centered
progress for first load; inline spinners for actions. Errors render a `Failure`-driven
message + retry; empty states render an explicit empty composable (no blank screen).

## Widget / component registry (living document)

Updated by the build after every new shared composable; checked by the build before every
new composable; audited by the build and `/review`. Feature-local composables that are not
reused live under the feature and need not be registered; anything shared MUST be. One entry
per composable:

```markdown
### ComponentName
- Path: `shared/ComponentName.kt` (or `feature/<name>/presentation/component/...`), under `app/src/main/kotlin/<package>/`
- Purpose: one line
- Props: the public parameter list (named, typed)
- States handled: default / pressed / disabled / loading (+ async states if applicable)
- Used by: screens/features using it
```

_(empty — first entry added by the first UI build)_

## Invariants

1. No visual value outside this file / `ui/theme`. Zero inline `Color(0x…)`, no
   raw `.sp` font sizes, no magic spacing — read tokens via `MaterialTheme.*` or the
   `AppSpacing`/`AppRadius` scales.
2. New tokens are added here (and in `ui/theme`) first, then used — never
   inline-then-backfill.
3. The registry never goes stale: building a shared composable and not registering it fails the
   gates .
4. Both themes stay in lockstep: any token that affects color must resolve correctly in
   light AND dark.
