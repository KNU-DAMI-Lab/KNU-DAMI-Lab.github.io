# Lab homepage rules
- Content lives only in `_data/*.yml` and page Markdown; HTML structure only in `_layouts/` and `_includes/`.
- One Figma component = one `_includes/*.html` file.
- Design tokens (colors, fonts, spacing) from Figma Variables go in `_sass/_tokens.scss` as CSS variables.
- Deploy: push to `main` → GitHub Actions (`.github/workflows/pages.yml`) → GitHub Pages.
- Figma file: https://www.figma.com/design/zphziO8divz0hrHJKHQgnd (use "Section 1"). Figma MCP on Starter plan hits its monthly call limit fast; batch reads.
