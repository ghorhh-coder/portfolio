# Agent Rules

## Tailwind CSS / Global CSS

- Never add unlayered global resets in `src/app/globals.css` or any imported CSS that set `padding`, `margin`, or `box-sizing` on `*`, `html`, or `body`.
- Tailwind utilities live in cascade layers; unlayered rules override them. This previously zeroed out padding utilities like `px-4`/`py-1.5` and broke the RESUME pill.
- If a reset is truly needed, wrap it in `@layer base { ... }` so Tailwind utilities can still override it. Prefer relying on Tailwind preflight instead of custom resets.
- After changing global CSS, verify in the browser that utility padding/margin still computes (e.g. `px-4` shows real left/right padding).
