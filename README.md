# Accessible Portfolio (HTML + CSS, No JS)

A single‑page, responsive “About Me + Projects” section built with semantic HTML and maintainable CSS. No JavaScript, no frameworks, no libraries.

## Folder structure

```
.
├── index.html
├── css/
│   └── styles.css
├── assets/
│   └── pfp.jpg
└── README.md
```

## How to run

Open `index.html` directly in your browser. That’s it.

## Accessibility notes

- Skip link `Skip to main content` before the header
- Landmarks: `header`, `nav`, `main`, `section`, `footer`
- One `h1`; logical heading order (`h2` for sections, `h3` for cards)
- Meaningful `alt` text for the avatar (decorative but described)
- High contrast color palette; visible `:focus-visible` outlines (no outline removal)
- Links have descriptive text or `aria-label`

## Validation

This page is designed to pass the W3C HTML and CSS validators with 0 errors.

## License

MIT

