# UI Rules

Human-readable constraints for everything user-facing. The machine-readable design
system (tokens, theme values, component registry) lives in `context/ui-context.md` — this
file says how to use it. Agents read both before any UI work; the gates enforce both.

## The golden rules

1. **Tokens only.** Zero hardcoded colors, point font sizes, or magic spacing
   values. Every visual value comes from a token in `context/ui-context.md`. This fails the gates —
   not a style nit.
2. **No static data as props.** Tab items, segment labels, and other build-time
   lists live INSIDE the view as explicit Swift — screens pass only dynamic data.
   No `ForEach` over static literal arrays passed in as parameters.
3. **Screens orchestrate, components render.** A screen composes sections; it never
   inlines section trees. Extract feature-local views to
   `App/Features/<Name>/Presentation/Components/<Concern>.swift` (shared ones to
   `App/Shared/`).
4. **Check the registry first.** Before building any component, check the registry
   in `context/ui-context.md`. If it exists, reuse it exactly; if you build it, register it.

## Layout

- Screen edge padding from spacing tokens (`Spacing.lg`); iPhone first, content adapts to
  size classes where a wider layout helps (the iPad layout is a developer decision).
- Respect the safe area on every screen; `.ignoresSafeArea()` only for backgrounds. No
  horizontal overflow; content wraps or scrolls. Respect Dynamic Type.

## Typography

- Font family `Inter` (`AppFont.sans`) applied once in `Core/Theme/Typography.swift`;
  views use `.font(Typography.*)`.
- The scale (title / body / label roles with weight + size) is defined in
  `context/ui-context.md` — never restate sizes inline (`.font(.system(size: 14))` fails gate 8).

## Components

For each core component (buttons, cards, inputs, badges, list rows, tab bars), follow
the spec in `context/ui-context.md` exactly. Required interaction states for anything
interactive: default, pressed, focused, disabled, loading. Required data
states for anything async: loading, empty, error, success.

## Accessibility (blocking)

- Text contrast ≥ 4.5:1; visible focus/selection states.
- `accessibilityLabel` on icon-only controls and meaningful images (decorative images
  hidden from VoiceOver); labels on inputs. Never use color as the only signal.
- Touch targets ≥ 44×44 pt; controls disabled while their async action runs.
- Text scales with Dynamic Type — no fixed-height containers that clip scaled text.

## Motion and performance

- Respect the Reduce Motion setting (`@Environment(\.accessibilityReduceMotion)`).
- Keep `body` cheap: no work in `body`, small views, lazy stacks / `List` for long content;
  reserve space for async content to avoid layout jumps.
- Images: cache and size appropriately; never block first render on a network image.

## Do not

- Use a raw `Color(red:…)`, a named system colour (`.red`) or a magic number where a token exists.
- Introduce a new visual pattern when the registry already has one for the job.
- Add a package or icon set not listed in `context/ui-context.md` / `context/architecture.md`.
