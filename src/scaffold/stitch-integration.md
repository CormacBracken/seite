### Google Stitch Integration

This project is configured to work with [Google Stitch](https://stitch.withgoogle.com), an AI-native UI design platform. The Stitch MCP server is available alongside the seite MCP server, giving coding agents access to both design and content tools in a single session.

**How it works:**
- Design pages in Stitch (homepage, blog post, about, docs) using prompts, images, or voice
- Use the Stitch MCP tools (`build_site`, `get_screen_code`, `get_screen_image`) to fetch design HTML
- Convert Stitch HTML into a Seite Tera template (`templates/base.html`), replacing static content with template variables (`{{ page.title }}`, `{{ page.content | safe }}`, etc.)
- Export the design system from Stitch as `DESIGN.md` at the project root — an agent-friendly markdown file documenting colors, typography, spacing, and component styles
- Extract structured design tokens into `data/brand.yaml` for use in templates as `{{ data.brand.colors.primary }}`, `{{ data.brand.fonts.heading }}`, etc.

**Key files:**
- `DESIGN.md` — Natural language design system specification (colors, typography, spacing, component styles). Consult before modifying templates or CSS
- `data/brand.yaml` — Structured design tokens for template use (`{{ data.brand }}`)
- `.claude/settings.json` — Both `seite` and `stitch` MCP servers are configured

**Design-to-template workflow:**
1. Fetch screen HTML from Stitch via MCP
2. Convert to Tera template: add `{% block content %}`, SEO `<head>` block, `{{ data.nav }}`, `{{ lang_prefix }}`, `{{ t.* }}` strings
3. Wire up `{{ data.brand }}` tokens for colors/fonts instead of hardcoded values
4. Build with `seite build` and validate

**Maintaining brand consistency:**
When modifying visual elements, always check `DESIGN.md` for the design rationale and `data/brand.yaml` for exact token values. Update both files when the design system changes.

