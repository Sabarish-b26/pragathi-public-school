# Contributing to Pragathi Public School

## Running Locally

No build step is required. Serve the repository root locally:

```bash
python -m http.server 8000
```

## Conventions

- Follow `.editorconfig` defaults (UTF-8, LF, 2 spaces, trailing newline).
- Reuse theme tokens (`:root` variables) in `style.css`.
- Keep the six active `.jpg` campus images at the repository root unless updating references in both `index.html` and `style.css`.
- Preserve skip-link, `<main>` landmark, `type="button"`, `aria-expanded`, `Escape` menu closing, and `prefers-reduced-motion` support.
