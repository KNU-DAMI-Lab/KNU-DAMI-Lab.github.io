# Maintaining this site

- Content lives in `_data/*.yml`, `_config.yml` and page Markdown files. HTML structure lives only in `_layouts/` and `_includes/`.
- One design component = one `_includes/*.html` file.
- Colors, fonts and spacing are CSS variables in `_sass/_tokens.scss`.
- Pages: `index.md` (Home), `research.md`, `members.md` (/people/), `publications.md`, `gallery.md`, `contact.md`.
- Deploy: push to `main` → GitHub Actions → GitHub Pages.
