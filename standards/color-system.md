# Situational color and theme rules

Source: the user-supplied “Founder – Global Color System & Theme Engine” brief,
integrated as framework guidance on 2026-12-11. This document defines selection
and implementation contracts; it does not claim that a token generator, theme
engine, exports or preview application already exist in Founder OS.

## Choose for the situation

For every UI task, inspect the product, audience, main task, industry, desired
brand impression, existing design system and accessibility needs before choosing
a palette. Make a situational, reversible choice without routinely asking the
user. Briefly record the reason in the project's design decision or handoff.
There is no globally preferred or automatically applied palette.

Existing brand guidelines and explicit user choices take precedence. Preserve an
existing theme unless changing it is requested. Industry recommendations below
are starting points, not mandatory assignments. Choose a different palette when
the actual product context supports it; do not infer suitability from industry
alone. Avoid introducing a second competing color system.

## Palette registry

The six values in each row are original colors in dark-to-light order. Preserve
them exactly. Assign them to primitive steps 900, 700, 500, 400, 200 and 50,
respectively, when implementing tokens. IDs are stable registration keys.
Descriptions and suggested industries are design guidance supplied in the brief,
not evidence of market preference. The brief identifies the first eight palettes
as an existing design reference and the remaining twelve as curated additions;
it provides no external attribution. Do not invent provenance or licensing claims.

| ID / Name | Character | Family | Suggested context | Original HEX values (900 ? 50) |
| --- | --- | --- | --- | --- |
| `cherry-cola` / Cherry Cola | Luxuriös, intensiv, elegant. | Rot | Luxusmarken; Gastronomie | #2B010B, #540012, #8F001A, #D4193C, #FF6B7A, #FFE7EA |
| `lavender` / Lavender | Kreativ, weich, modern. | Violett | Wellness & Gesundheit | #4B2E83, #6C44D9, #9671F6, #BCA6FF, #DDD0FF, #F5F2FF |
| `tropical-aqua` / Tropical Aqua | Frisch, lebendig, maritim. | T?rkis | Reisen & Lifestyle | #004D4D, #007E7A, #00B3A6, #34DCC7, #A6F4EA, #E8FFFB |
| `ruby-red` / Ruby Red | Kräftig, emotional, dynamisch. | Rot | Fitness & Sport | #5B0A14, #8F0417, #E11D3A, #FF4757, #FFA3AE, #FFE8EB |
| `desert-sand` / Desert Sand | Warm, natürlich, hochwertig. | Braun | Immobilien & Architektur | #3E2A1F, #6B4426, #A0673A, #D9A870, #F4D9B6, #FFF6E8 |
| `electric-cyan` / Electric Cyan | Futuristisch, digital, technologisch. | Blau | KI & SaaS | #001F2E, #003E5C, #007EA7, #00C2FF, #7BEFFF, #E6FCFF |
| `olive-luxe` / Olive Luxe | Organisch, elegant, natürlich. | Gr?n | Nachhaltigkeit | #2B3A0A, #4D6B17, #7A9F2A, #B4D658, #D9EC9A, #F5FAE6 |
| `peach-sorbet` / Peach Sorbet | Freundlich, warm, sanft. | Orange | Beauty & Kosmetik | #7A2E1E, #C24D33, #FF7A59, #FFA98A, #FFD6C2, #FFF4EF |
| `midnight-blue` / Midnight Blue | Seriös, professionell, zeitlos. | Blau | Finanzen & Business | #070F26, #14274E, #244A8F, #407BFF, #A3C4FF, #EDF4FF |
| `emerald-forest` / Emerald Forest | Natürlich, exklusiv, nachhaltig. | Gr?n | Nachhaltigkeit | #052E21, #07543B, #09875D, #20C997, #91E5C1, #E9FFF5 |
| `golden-honey` / Golden Honey | Luxuriös, sonnig, optimistisch. | Gelb | Reisen & Lifestyle | #382400, #795000, #C48A08, #FFBF24, #FFE19A, #FFF9E8 |
| `rose-quartz` / Rose Quartz | Sanft, elegant, romantisch. | Rosa | Beauty & Kosmetik | #4D1832, #8C345C, #C45B87, #E98FB4, #F8C7DB, #FFF0F6 |
| `arctic-steel` / Arctic Steel | Minimalistisch, sachlich, industriell. | Blaugrau | Finanzen & Business | #101820, #263746, #526779, #8EA4B8, #CEDCE6, #F3F7FA |
| `burnt-orange` / Burnt Orange | Erdig, energisch, charakterstark. | Orange | Gastronomie | #421708, #82300E, #C45112, #F47C32, #FFC49E, #FFF1E7 |
| `mocha-cream` / Mocha Cream | Gemütlich, edel, zeitlos. | Braun | Immobilien & Architektur | #241712, #50372C, #856451, #B79780, #E0CDBB, #FAF5EF |
| `neon-lime` / Neon Lime | Sportlich, rebellisch, futuristisch. | Gr?n | Fitness & Sport | #1C2900, #405900, #79A600, #B7F500, #DBFF86, #F5FFE2 |
| `cosmic-violet` / Cosmic Violet | Mystisch, technologisch, kreativ. | Violett | KI & SaaS; Gaming & E-Sport | #17082F, #351269, #6525B5, #984BFF, #CCA3FF, #F4EAFF |
| `ocean-teal` / Ocean Teal | Ruhig, vertrauenswürdig, modern. | T?rkis | Wellness & Gesundheit | #06292F, #0C4F59, #147D89, #39B5BD, #9FE1E3, #EBFAFA |
| `graphite-noir` / Graphite Noir | Exklusiv, reduziert, monochrom. | Grau | Luxusmarken | #090909, #1C1C1E, #38383C, #737379, #C6C6CC, #F5F5F7 |
| `magenta-pulse` / Magenta Pulse | Expressiv, mutig, außergewöhnlich. | Magenta | Gaming & E-Sport | #350A29, #75104F, #B91C83, #F238B5, #FFA3E3, #FFEBF9 |

## Token architecture

- Keep one central source of truth in the consuming design system. Register any
  additional palette there with ID, display name, description, family, character,
  tags, recommended industries/use cases, provenance and supported modes. Do not
  duplicate palette constants across UI components and export files.
- Separate primitive colors, semantic roles and component aliases. Components
  consume semantic/component tokens instead of hardcoded HEX values.
- For a full scale, use steps 50, 100, 200, 300, 400, 500, 600, 700, 800, 900 and
  950. Preserve the six anchors. Prefer OKLCH interpolation for missing steps and
  add a darker 950. Verify monotonic lightness and valid sRGB output; use gamut
  mapping for generated values without modifying original anchors. Twenty full
  scales produce 220 primitives from 120 original colors.
- Define palette-independent roles for background, foreground, surface,
  surface-elevated, primary, primary-foreground, primary-hover, primary-active,
  secondary, secondary-foreground, accent, accent-foreground, muted,
  muted-foreground, border, input, ring, focus, selection, card, card-foreground,
  popover, popover-foreground, sidebar, sidebar-foreground, success, warning,
  error, info, disabled, overlay and chart-1 through chart-6.
- Keep success, warning, error and info meanings consistent across brand
  palettes. Add readable on-status text roles where needed. Charts and statuses
  require labels, symbols, patterns or another cue beyond hue alone.

## Theme integration

Use the existing stack and controls. In a UI implementation, configure palette
and display mode independently; support light, dark and system modes. Change
themes without reload, persist validated preferences and follow system changes
only in system mode. Handle unavailable storage and invalid/obsolete preferences
with a documented fallback. Keep a user's valid current choice on save failure.

Resolve the initial theme before visible rendering where the stack permits it.
For SSR, use a consistent server/client initialization strategy and avoid hydration
mismatches. Keep transitions short, honor reduced motion and do not animate the
initial theme resolution. Clean up system preference listeners. Custom palettes
must satisfy the same schema and contrast checks as registered ones.

A framework without a UI needs reusable theme guidance and documented integration,
not an unrelated application or a new dependency stack. A palette registration
alone does not certify support for light/dark mode; verify semantic mappings.

## Accessibility and visual discipline

Compute contrast from actual rendered foreground/background combinations. For
WCAG 2.2 contrast checks, normal text needs 4.5:1 for AA and 7:1 for AAA; large
text needs 3:1 for AA and 4.5:1 for AAA. Large text means at least 18 pt, or 14 pt
bold. Relevant non-text UI boundaries and state indicators need 3:1 against
adjacent colors where the criterion applies. Evaluate overlays after compositing.

Select foregrounds and semantic shades from measured contrast. Preserve original
colors; use suitable pairings or generated shades instead of changing anchors.
Test hover, active, selected, disabled and focus states, both modes, keyboard
navigation and color-vision-independent cues. Document exemptions and failures;
contrast checks alone do not prove full WCAG conformance.

References: W3C explanations of [enhanced text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html)
and [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).

Follow the existing [UI rules](ui.md): calm surfaces, clear hierarchy, consistent
spacing, responsive layouts and restrained accents. The 60/30/10 allocation of
base, secondary and accent surfaces is optional guidance, not a quota. Use effects
only when they support the task. Honor project branding and accessibility first.

## Preview and exports when implementing a color library

Use the existing design-system, Storybook or development environment. A suitable
internal preview should expose all palettes and scales; HEX, RGB, HSL and OKLCH;
single-color and full-palette copy; search; family/use-case filters; palette
comparison; contrast results; mode/theme switching; and exports. Copy success
requires a successful clipboard write, with readable failure and retry/manual copy.

Preview representative navigation/sidebar, hero, primary/secondary buttons,
cards/KPIs, charts, forms, checkboxes/switches, tables, badges, dialogs, dropdowns,
notifications, pricing and progress. Show hover, active, disabled and focus states.
Every interactive example must have a real local state/action; use isolated sample
data. Check keyboard, narrow views, large text, cancellation and return paths.

Derive applicable CSS custom properties, JSON, TypeScript, Tailwind configuration,
SCSS, W3C Design Tokens and Figma-compatible token JSON from the same source.
Name the supported target format/version; do not claim interoperability from a
filename alone. Avoid requiring formats that do not fit the consuming stack.

## Verification and delivery

For an actual implementation, test all 20 registrations, all 120 exact anchors,
220 primitive tokens, valid HEX/sRGB values, lightness ordering, semantic-role
completeness, measured contrast, both modes, system changes, theme switching and
persistence failure/recovery. Check each implemented export against its target
format and run the project's applicable lint, typecheck, tests and build.

Record changed files, selection rationale, architecture, performed checks and
limits in the project handoff. Distinguish rules from implemented features and
manual UI checks from static validation. Existing project pins are updated only
deliberately; adding these rules does not restyle existing products.
