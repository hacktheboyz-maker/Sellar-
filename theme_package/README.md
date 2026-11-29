# SELLAR | Brand & frontend developer kit
Version 1.0 • Selected concept C: Blockchain Commerce Mark

**Tagline:** Trade with Trust.

Sellar is an African-first B2B cross-border commerce platform powered by Stellar and programmable escrow. The visual identity combines the confidence of a financial institution with the simplicity of a modern marketplace. The package-shaped S symbolizes goods, commerce and blockchain technology. Use generous whitespace, a clear hierarchy, restrained indigo accents and legible financial information. Prefer a light default storefront and a selectable dark mode for dashboards.

## Brand palette (from the selected concept board)

| Token | Hex | Use |
|---|---|---|
| Primary indigo | #4F46E5 | Main CTA, links, selected tabs, brand accents |
| Secondary emerald | #10B981 | Positive activity, growth, decorative accents |
| Accent amber | #F59E0B | Escrow highlights, attention, commerce accent |
| Midnight slate | #0F172A | Headings, wordmark-aligned dark surfaces |
| Snow | #F8FAFC | Light app background |
| White (supporting) | #FFFFFF | Light cards and contrast |

The logo is the previously generated raster artwork; its purple and gold shades are retained as-is rather than recolored to exact UI token values. Semantic colors in the CSS are additional proposed shades for readable success, warning, error and focus states. Do not use color alone for transaction status; pair it with a label or icon. Use dark amber/green text on pale surfaces rather than bright brand colors for small text.

## Typography and components
- Headings: Plus Jakarta Sans, 600–800; body: Inter, 400–600. The CSS uses system fallbacks; font files are not bundled. Load licensed fonts through your application's normal font setup if needed.
- Body 14–16px; page headings 28–36px; dashboard values 28–40px with tabular digits. Use 4px spacing increments and 10–16px card/control corners.
- Main action: indigo with white text; secondary action: outline or neutral surface. Use status labels such as Funded, In transit, Completed, Disputed and Refunded.
- Use Lucide-style line icons, responsive layouts and visible keyboard focus. Show currency units explicitly, and distinguish confirmed on-chain balances from pending transactions.

## Logo assets
- `assets/sellar-logo.png`: transparent PNG, trimmed for web use; full wordmark and tagline.
- `assets/sellar-logo-original.png`: unchanged generated original with transparent background.
- `assets/sellar-icon.png`: extracted package mark, centered on a transparent 512×512 canvas.
- `assets/favicon.ico`: icon in common browser sizes.

Keep the logo's proportions intact. Allow clear space around the mark; for small UI placements use the icon alone. Use the full dark wordmark on a light surface (including a light logo panel in dark mode). No monochrome or vector master is included; these are raster assets. Do not stretch or recolor the artwork.

## React / Vite usage
Copy `assets/` to `src/assets/` and `theme/` to `src/theme/`. In your app entry point:

```tsx
import './theme/sellar-theme.css';
```

In a component:

```tsx
import logo from './assets/sellar-logo.png';
export function Brand() {
  return <img src={logo} alt="Sellar — Trade with Trust" width={220} />;
}
```

Adjust the import path for your component location. Set `document.documentElement.dataset.theme = 'dark'` to switch to dark mode; set it to `'light'` for light mode. Store the preference in your app if desired. For a Tailwind v4 project, import `tailwind-v4.css` instead of the plain theme file, adjusting its relative imports if you move files. Example: `className="bg-panel text-foreground border border-line rounded-xl"`. No Tailwind installation is bundled. For the browser icon, copy `favicon.ico` into your public folder and reference `/favicon.ico` in the HTML head.

## Files and preview
`theme/tokens.json` is the machine-readable source of the brand and theme values. `theme/sellar-theme.css` is standalone CSS; `theme/tailwind-v4.css` is an optional Tailwind v4 mapping. Open `preview.html` in any modern browser to see a sample interface and switch between modes. It uses local files only. The sample is a visual prototype, not a live wallet or escrow integration.
