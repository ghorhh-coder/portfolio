# Tailwind CSS / Global CSS Rule

Never add unlayered global resets in `src/app/globals.css` or any imported CSS that set `padding`, `margin`, or `box-sizing` on `*`, `html`, or `body`.

Tailwind utilities are cascade-layered; unlayered rules override them. This previously zeroed utilities like `px-4`/`py-1.5` and broke the RESUME pill.

If a reset is required, wrap it in `@layer base { ... }` so utilities can override it. Prefer Tailwind preflight over custom resets. After global CSS changes, verify computed padding/margin in the browser.
