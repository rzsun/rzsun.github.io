# AGENTS.md

Personal blog built with Jekyll and hosted on GitHub Pages (`rzsun.dev`).

## Guiding Principle
Keep everything as simple, minimal, and concise as possible—both in styling and in code.

## Conventions
- **Local dev:** `bundle exec jekyll serve --livereload` (Ruby 3.1.2 / Jekyll 4.2).
- **Styling:** Keep all custom styles in `styles.scss` (with `_sass/_syntax.scss` for code highlighting). Do not add CSS frameworks, external fonts, or extra Sass partials unless necessary.
- **Theming:** Use the CSS custom properties in `styles.scss` (`--bg`, `--text`, `--heading`, `--muted`, `--link`, `--border`, `--surface`, `--code`) so both light and dark modes work consistently.
- **JavaScript:** Avoid JS unless strictly needed; keep any script tiny and inline (currently only the dark/light theme toggle).
- **Layouts & HTML:** Keep templates minimal, semantic, and responsive (`_layouts/default.html`, `_layouts/post.html`, `_layouts/page.html`, `_includes/head.html`).
- **Posts:** Live in `_posts/` as `YYYY-MM-DD-slug.md`. Optional banner support via `header-image` and `header-title-color` front matter.
