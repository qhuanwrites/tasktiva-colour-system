# TaskTiva design task — Dark and light colour system for a marketplace

A single self-contained page with the colour tokens for a marketplace like TaskTiva: text,
borders, status, focus and charts — with measured contrast in light and dark.

## Files

- `index.html` — the colour system page. Inline CSS, inline SVG and a small inline script; no outside files.
- `colour-1280.png`, `colour-390.png` — light theme screenshots at 1280 and 390 px wide.
- `colour-1280-dark.png`, `colour-390-dark.png` — dark theme screenshots.

Open `index.html` in any browser (no server, no network). Add `?theme=dark` to the URL to start in the dark theme.

## What it shows

- Text and surfaces: --text, --muted, --accent, --accent-ink, --panel, --border with hex values and ratios.
- Status: ok, warn, bad pills on their tinted backgrounds.
- Focus: a 3 px focus ring, offset 2 px, shown on a button.
- Charts: four series colours and an SVG bar chart with example data.
- A measured contrast table (WCAG 2.2 AA) at the bottom.

## Measured contrast

| Pair | Light | Dark |
|---|---|---|
| Body text on page | 17.82:1 | 15.70:1 |
| Muted text on page | 7.56:1 | 8.79:1 |
| Accent link on page | 8.04:1 | 8.78:1 |
| Button text on accent | 8.04:1 | 8.33:1 |
| Text on panel | 16.32:1 | 13.97:1 |
| Border on page | 3.65:1 | 3.38:1 |
| Status ok | 6.67:1 | 8.21:1 |
| Status warn | 6.67:1 | 8.99:1 |
| Status bad | 6.94:1 | 7.92:1 |
| Focus ring on page | 8.04:1 | 8.78:1 |
| Chart series 1 | 8.04:1 | 8.78:1 |
| Chart series 2 | 7.58:1 | 10.62:1 |
| Chart series 3 | 7.48:1 | 11.28:1 |
| Chart series 4 | 8.15:1 | 9.11:1 |

## Accessibility

- Keyboard: a skip link, a visible 3 px focus outline, native button and details/summary controls;
  the theme toggle is a real button with aria-pressed.
- The theme follows prefers-color-scheme by default and can be switched with the button.
- The logo SVG and the chart SVG have role="img" and an aria-label; other marks are text.

## Licence

All drawings are original (the check-mark logo and the bar chart). No third-party assets.
