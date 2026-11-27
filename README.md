# TypoLab

**A free, open-source playground for building a complete web type system on a live page.**

Pick your fonts, set a body size and a scale ratio, then tune line height, letter spacing, weight and spacing for every text style while watching a real blog homepage and article update. TypoLab checks your choices against common typography rules and exports the result as a spec table, CSS variables or JSON.

**Live app:** https://ashutoshkr-singh.github.io/typolab/

---

## Why

Most type-scale tools only give you font sizes. A usable type system also needs line height, letter spacing, weights, line length and spacing, and you have to see them on real content. TypoLab puts all of that in one place.

## Features

- **Any Google Font** for headings, body/UI and mono (variable axes like width are supported)
- **Modular scale** from a body size (16 / 17 / 18px or custom) and a ratio (presets or custom)
- **13 text styles**: Display, H1–H4, Lead, Body, Small, UI Medium, UI Small, Label, Code block, Inline code
- **Per-style controls**: font, weight, width axis, scale step or fixed size, line height, letter spacing, colour, uppercase
- **Live preview**: a blog homepage (hero, post cards, archive, newsletter) and a full article page
- **Desktop and mobile** values kept separately, with a 390px mobile preview
- **Values in use**: a live table of every size and line height, showing calculated vs rounded values in Finalise mode
- **Rule checks**: line height and tracking ranges per style, heading levels that are too close, characters per line, 4px line-height grid
- **Spacing and colour tokens** for the whole page
- **Click any text** in the preview to edit the style it uses
- **Export**: Markdown spec table, CSS custom properties + classes, or JSON
- **Share link**: one URL that opens your exact settings
- **Flexible workspace**: collapse the sidebar to an icon rail, close the settings panel, minimise any card, or switch to focus mode
- **Warm light and dark themes** (or follow your system) designed for long sessions
- **Keyboard shortcuts**: `[` sidebar · `]` settings panel · `F` focus mode · `T` theme · `Esc` exit
- **Auto-saves** in your browser. No account, no backend, no tracking.

## How to use

1. **Scale**: choose fonts, a body size and a ratio.
2. **Text styles**: open each style and tune line height and letter spacing until the hints turn green.
3. **Spacing**: set page margin, article width, gaps and padding. Keep line length within the target.
4. **Colours**: set page, text and hero colours.
5. Switch to **Mobile** and repeat steps 1 and 3 for small screens.
6. **Export** the table for your design handoff or the CSS for development.

## The rules TypoLab checks

| Rule | Guideline |
|---|---|
| Body size | 16–18px for long-form reading |
| Line height, headings | about 1.2–1.45 up to 24px, 1.1–1.35 up to 32px, 0.95–1.2 above |
| Line height, body and UI | about 1.45–1.75 (1.35–1.6 below 16px) |
| Letter spacing | negative for large headings, 0 for body, +0.03 to +0.1em for uppercase labels |
| Hierarchy | each heading level at least 10% larger than the next |
| Line length | 60–75 characters on desktop, 35–55 on mobile |
| Grid | line heights snap to multiples of 4px |

These are widely used conventions, not hard limits. Trust your eyes on real content.

## Run locally

TypoLab is one HTML file with no build step.

```bash
git clone https://github.com/Ashutoshkr-singh/typolab.git
cd typolab
# open index.html in your browser
```

An internet connection is needed to load Google Fonts.

## Contributing

Issues and pull requests are welcome. Ideas: more preview templates, more export formats (Tailwind, Figma variables, Style Dictionary), and contrast checks.

## License

[MIT](LICENSE)
