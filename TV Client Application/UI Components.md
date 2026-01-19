UI Components (TV Application)
==============================

This document covers the reusable UI components in the TV client application, including focus management, remote-control navigation, buttons, loading states, error handling, and the design system tokens that keep signage experiences consistent. These components power both the Android TV and desktop autoplay targets and are optimized for large-screen readability plus D-pad input.

Overview
--------

The TV UI kit is built with Compose Multiplatform and Material 3, then extended with TV-specific focus behavior, typography, and motion. Shared primitives live inside the core/ui module so features can reuse:

- Focus-aware wrappers and navigation helpers.
- Buttons with animated focus states and remote key handling.
- Loading indicators, error templates, and progress overlays.
- Decorative elements (blurred gradients, overlays) tuned for signage.
- Theme tokens (colors, typography, sizes, shapes) sized for 3–5 meter viewing distances.

Component Architecture
----------------------

![component-architecture.svg](media/tv-client-application/ui-components/component-architecture.svg)

Theme → primitives → composite screens is the standard hierarchy. Theme tokens (colors, typography, spacing) feed low-level components such as buttons, cards, and overlays. Feature modules compose these primitives into menu pickers, autoplay overlays, diagnostics cards, and other surfaces.

Focus Management System
-----------------------

Focus handling is the most critical part of the TV kit because users rely entirely on the remote. Every interactive element applies the same modifier chain to keep behavior predictable.

![focus-management.svg](media/tv-client-application/ui-components/focus-management.svg)

### Core Focus Modifiers

| Modifier / Hook              | Purpose                              |
|------------------------------|--------------------------------------|
| `focusRequester(focusRequester)` | Programmatically grab focus on enter |
| `onFocusChanged { … }`       | Track focus state for visuals         |
| `onKeyEvent { … }`           | Handle D-pad events before default handling |
| `focusable()`                | Mark element as part of focus graph   |

### Visual Indicators

- Backgrounds crossfade between primary (focused) and neutral (unfocused) colors.
- Text alpha ramps from 1.0 when active to 0.5 when inactive.
- Icons swap between active/inactive assets; cards dim when unselected.

### Requesting Initial Focus

When a component appears it explicitly requests focus via `LaunchedEffect` + `focusRequester`. This guarantees the first actionable element is highlighted without requiring manual input.

Remote Control Key Events
-------------------------

| Key / Event          | Standard Action                              |
|----------------------|----------------------------------------------|
| DirectionLeft        | Previous story, previous menu item, back column |
| DirectionRight       | Next story, next menu item, forward column     |
| DirectionCenter/Enter| Activate focused control (play, toggle, select) |
| Back/Escape          | Return to previous screen or close overlay    |
| Spacebar             | Toggle autoplay pause/play                    |

Key handlers return true only when an event is consumed; otherwise propagation continues so parent components can react.

Core UI Components
------------------

### PlayButton

| Property      | Description                                  |
|---------------|----------------------------------------------|
| `text`        | Button label                                  |
| `onClick`     | Invoked on Enter or DirectionCenter            |
| `focusRequester` | Optional external requester for initial focus |
| `iconContentDescription` | Optional accessibility text       |

Behavior: background animates on focus, icon scales with focus state, text alpha mirrors focus, and Enter/Center events bubble into `onClick`.

### TextButton

| Property  | Description                        |
|-----------|------------------------------------|
| `text`    | Label                               |
| `onClick` | Handler                             |
| `enabled` | Controls alpha + focus availability |
| `focusRequester` | Optional focus control      |

Used for secondary actions (settings, back). Shares the same focus modifier chain but skips icon rendering for a lighter footprint.

### CategoryCard

| Property     | Description                                |
|--------------|--------------------------------------------|
| `text`       | Category name                               |
| `icon`       | Painter when inactive                       |
| `activeIcon` | Painter when focused/selected               |
| `isSelected` | Toggles checkbox + semantics state          |
| `onToggle`   | Runs on Enter/Center                        |

Cards dim when not selected, swap icons when focused, and expose semantic `selected=true` for accessibility tooling.

### ProgressButton

| Property          | Description                                  |
|-------------------|----------------------------------------------|
| `onClick`         | Triggered by manual or auto click             |
| `autoClickEnabled`| Enables countdown auto activation             |
| `autoClickDelayMs`| Delay before auto-click (default 15s)         |
| `content`         | Slot that receives a `Boolean` (isFocused)    |

When focused, the button starts a progress overlay; reaching 100% invokes `onClick`. Losing focus cancels the timer. Manual Enter/Center events always fire immediately.

### LoadingIndicator

- 12-dot circular indicator with a "missing" dot orbit for a subtle motion.
- Configurable diameter via theme sizes.
- Used inline or inside the full-screen LoadingScreen, which centers the indicator and optional title text.

### ErrorScreen

| Property    | Description                              |
|-------------|------------------------------------------|
| `title`     | Optional override (default localized copy)|
| `description`| Optional body text                       |
| `onRetry`   | Invoked when retry button activates       |

Includes gradient background circles, centered stack of title/description, and a primary retry button that requests focus automatically.

### CircleWithBlur

Decorative gradient circle with blur used behind error/diagnostic cards or as ambient accents on autoplay screens. Supports configurable radius, offset, and color pairings.

Theme System
------------

Theme tokens are exposed via composition locals so components never hardcode values.

### Colors

- Dark base palette with high-contrast text.
- Focus state color is vivid orange (#E85B0F); secondary surfaces stay charcoal gray.

### Typography

| Style          | Font          | Weight | Size  | Usage                     |
|----------------|---------------|--------|-------|---------------------------|
| displayLarge   | Roboto        | Black  | 60sp  | Welcome + load screens    |
| displayMedium  | MuseoCyrl     | Italic | 52sp  | Story employee names      |
| displaySmall   | Roboto        | Black  | 50sp  | Menu titles               |
| headlineLarge  | Druk          | Black  | 46sp  | Story body text           |
| headlineMedium | Roboto        | Bold   | 30sp  | Menu items, event info    |
| labelLarge     | Roboto        | Black  | 20sp  | Primary buttons           |
| labelMedium    | Roboto        | Black  | 14sp  | Secondary buttons / chips |

Fonts are bundled via Compose resources to guarantee availability on both Android TV and desktop.

### Size Tokens (TvSizes)

| Category | Token                  | Value | Usage |
|----------|------------------------|-------|-------|
| Buttons  | `buttonHeightSmall`    | 50dp  | Secondary buttons |
|          | `buttonHeightMedium`   | 60dp  | Play/menu buttons |
|          | `buttonHeightLarge`    | 100dp | Hero buttons |
| Width    | `startButtonWidth`     | 210dp | Play button |
|          | `menuButtonWidth`      | 190dp | Menu entries |
| Icons    | `menuItemIconSize`     | 40dp  | Category icons |
|          | `iconSmall`            | 24dp  | Generic glyphs |
| Spacing  | `gapTiny` → `gapXXLarge`| 2–50dp| Layout rhythm |
| Padding  | `paddingHorizontalScreen` | 100dp | Edge gutters |

### Shapes

Rounded corner set spans 4dp (chips) to 210dp (pill buttons). Components select from `extraSmall`, `small`, `medium`, `large`, and `extraLarge` presets for consistency.

Component Integration Patterns
------------------------------

![state-management-integration.svg](media/tv-client-application/ui-components/state-management-integration.svg)

- Components bind to MVI-style state + intent contracts: state flows feed UI, intents dispatch user actions, and reducers update state.
- Autoplay-aware screens implement lifecycle callbacks so entering/leaving a feature resets indexes, restarts timers, and restores focus.
- Shared navigation coordinators translate remote events into feature intents, keeping focus/scroll logic isolated from rendering.

Development Best Practices
--------------------------

- Reuse core/ui primitives before writing new components.
- Inject theme tokens via `LocalTvColorsPalette`, `LocalTvTypography`, `LocalTvSizes`, and `LocalTvShapes` instead of hardcoding values.
- Add optional `FocusRequester` parameters whenever a component might need to grab focus.
- Keep key handlers precise: return true only when the component actually consumes the event.
- Use previews (desktop target) to validate focus visuals and typography without running on hardware.