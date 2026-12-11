# Project memory

## Product intent & audience

- Robot cleaning booking site (robo-vacuum/cleaning services), built with Vite + React.
- Screens: home, catalog, booking flow, customer dashboard, auth.

## Brand personality & voice

- Green-focused brand identity suggesting eco/clean/tech feel.

## Visual design & UX direction

- Theme switched from light green to dark theme via an appended override layer in a single stylesheet.
- Palette: deep green-black page backgrounds, slightly raised dark surfaces for cards/panels, light text, brightened green accents/buttons for contrast on dark backgrounds.
- All component types restyled consistently: inputs, dropdowns, modals, toasts, booking flow.
- Accent brightness is tunable; user may want darker/lighter or a different accent color.

## Decisions, constraints & rationale

- Implemented dark theme as appended CSS overrides rather than rewriting the base stylesheet, to minimize risk and keep all screens in sync.
- Brightened green accents deliberately to preserve readability/contrast on dark surfaces.

## Open questions & assumptions

- Exact shade/darkness of the dark background not yet confirmed by user.
- Whether accent color should remain green or change is undecided.
- Base light-green styles still exist underneath the override layer; may warrant cleanup later.