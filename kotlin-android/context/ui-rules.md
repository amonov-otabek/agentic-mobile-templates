# UI Rules

Human-readable constraints for everything user-facing. The machine-readable design
system (tokens, theme values, component registry) lives in `context/ui-context.md` — this
file says how to use it. Agents read both before any UI work; the gates enforce both.

## The golden rules

1. **Tokens only.** Zero hardcoded hex colors, raw `sp` font sizes, or magic spacing
   values. Every visual value comes from a token in `context/ui-context.md`. This fails the gates —
   not a style nit.
2. **No static data as parameters.** Nav items, tab labels, and other build-time
   lists live INSIDE the composable as explicit Kotlin — screens pass only dynamic data.
   No mapping over static literal lists passed as parameters.
3. **Screens orchestrate, components render.** A screen composes sections; it never
   inlines section trees. Extract feature-local composables to
   `feature/<name>/presentation/component/<Concern>.kt` (shared ones to
   `shared/`).
4. **Check the registry first.** Before building any component, check the registry
   in `context/ui-context.md`. If it exists, reuse it exactly; if you build it, register it.

## Layout

- Screen edge padding from spacing tokens (`AppSpacing.lg`); content adapts to phone
  and tablet widths (use window size classes / `BoxWithConstraints` where a wider layout helps).
- Edge-to-edge on every screen: consume `WindowInsets` (`Scaffold` content padding,
  `safeDrawingPadding()`, `imePadding()`); nothing sits under the status bar, cutout or
  gesture bar. No horizontal overflow; content wraps or scrolls. Respect the OS font-scale setting.

## Typography

- Font family `Inter` (`AppFonts.sans`) applied once across the Material 3 `Typography`
  in `ui/theme/Type.kt`; composables read `MaterialTheme.typography.*`.
- The scale (headline / title / body / label levels with weight + size) is defined in
  `context/ui-context.md` — never restate sizes inline.

## Components

For each core component (buttons, cards, inputs, badges, list items, nav bars), follow
the spec in `context/ui-context.md` exactly. Required interaction states for anything
interactive: default, pressed, focused, disabled, loading. Required data
states for anything async: loading, empty, error, success.

Naming: one top-level composable per file, the file named after it in PascalCase
(`SignInForm.kt` holds `SignInForm`; the one exception is `App.kt`, see `architecture.md`); package names lowercase. Screens end in `Screen`.
Every composable that emits UI takes `modifier: Modifier = Modifier` as its first optional
parameter and applies it to its root element.

## Accessibility (blocking)

- Text contrast ≥ 4.5:1; visible focus/selection states.
- `contentDescription` on icon-only controls and meaningful images (`null` for decorative
  ones); labels on inputs. Never use color as the only signal.
- Touch targets ≥ 48×48 dp; controls disabled while their async action runs.
- Text scales with the OS setting — no fixed-height containers that clip scaled text.

## Motion and performance

- Respect the OS "remove animations" setting (animator duration scale `0` → no decorative motion).
- Keep composables skippable: stable, immutable parameters; `key`s on lazy list items;
  `remember` for derived values; reserve space for async content to avoid jank.
- Images: cache and size appropriately; never block first frame on a network image.

## Do not

- Use a raw `Color(0x…)`, `Color.Red`, a raw `.sp` or `RoundedCornerShape(8.dp)` where a token exists.
- Introduce a new visual pattern when the registry already has one for the job.
- Add a library or icon set not listed in `context/ui-context.md` / `context/architecture.md`.
