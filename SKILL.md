---
name: rifframe
description: >-
  Pulls real, consistent website sections into a project instead of writing
  markup by hand. Use when building or assembling a landing page or marketing
  site and you want ready-made sections (hero, pricing, testimonials, FAQ,
  features, contact, footer, 33 types in total) as clean Tailwind v4 HTML.
  Sections come from Rifframe's catalog of 270+ blocks that share one set of
  design tokens, so anything you pull stays consistent and restyles to any brand
  by overriding a few CSS variables.
---

# Rifframe

A catalog of 270+ website sections served over MCP and a REST API. Each section
is plain Tailwind v4 markup (no JS, no dependencies) and reads from one set of
semantic design tokens, so any combination stays consistent and restyles to a
brand by overriding the CSS variables once.

## Connect

MCP server (Streamable HTTP, no API key during the beta), one endpoint for any
client: `https://rifframe.app/api/mcp`

- Claude Code: `claude mcp add --transport http rifframe https://rifframe.app/api/mcp`
- Codex (`~/.codex/config.toml`): `[mcp_servers.rifframe]` then `url = "https://rifframe.app/api/mcp"`
- Cursor / VS Code / Windsurf / others: add the endpoint to the client's MCP
  config (`mcpServers` or `servers` block).

Plain HTTP also works: the same catalog is a REST API at
`https://rifframe.app/api/v1/sections`.

## Tools

- `search_sections(query, type?)`: search by intent, in English (the index is
  English-only, so translate the user's intent first). Examples: "pricing with
  billing toggle", "social proof stats". Returns ids, titles, tags, the
  `elements` each section contains, and a live `preview` URL. An empty query
  returns a featured set, one section per type.
- `get_section(id, items?, anchors?, surface?)`: fetch one section as Tailwind
  HTML plus typed slots. Each text slot carries its current sample copy and a
  writing hint (length, tone); image slots carry an aspect ratio. `items=N`
  re-renders the main repeatable group (cards, FAQ rows, plans) with N items
  when the section is scalable. `anchors=true` keeps `data-slot` attributes for
  deterministic filling. `surface` sets the background role (light, muted, dark).
- `compare_sections(ids)`: thumbnails of up to 4 candidates side by side, to
  pick visually instead of guessing from names.
- `suggest_sections(brief, maxSections?)`: given a brief describing the page,
  returns a recommended ordered sequence of section types and specific ids.
  No LLM involved, pure keyword scoring. Use as a starting point, then swap
  sections as needed.
- `compose_page(sections, title?)`: assemble multiple sections into a single
  standalone HTML page. Pass an ordered list of section ids (strings or objects
  with `{id, surface?, items?}`). Returns self-contained HTML with Tailwind CSS
  inlined, ready to preview in a browser.
- `get_section_thumbnail(id)`: returns the rendered screenshot of a single
  section as an inline image. Useful in visual MCP clients.
- `get_tokens()`: the CSS variable block every section consumes. Paste it once
  into the project's Tailwind v4 CSS entry, override the values with the brand
  colors, and every section pulled afterwards is on-brand.

## Resources

The server also exposes MCP resources for browsable catalog access:

- `rifframe://catalog`: full catalog as JSON (all 270+ sections with metadata).
- `rifframe://tokens`: the CSS token contract as raw CSS.
- `rifframe://sections/{type}/{style}/{name}`: read any section as HTML.

## Prompt templates

Three built-in prompts guide the agent through common workflows:

- `build-landing-page(brief, tone?)`: step-by-step workflow to build a complete
  landing page from a brief.
- `build-full-site(brief)`: plan and build a multi-page website with shared
  nav and footer.
- `add-section(need)`: find and integrate a single new section into an existing
  page.

## REST API

Every tool maps to a REST endpoint, so the catalog also works with zero setup
(no MCP, plain HTTP):

- search: `GET /api/v1/sections?q=...&type=...&tags=...&scalable=true&density=compact` (`?all=1` for the full list)
- one section: `GET /api/v1/sections/{type}/{style}/{name}?items=N&anchors=true`
  (add `?format=document` for a standalone HTML preview page)
- batch: `POST /api/v1/sections/batch` with `{sections: ["id1", {id: "id2", surface: "dark"}]}`
- tokens: `GET /api/v1/tokens` (`?format=css` for raw CSS)
- OpenAPI spec: `GET /openapi.json`

## Workflow

1. Install the tokens once (`get_tokens`), override a few variables with the
   project's brand colors.
2. Search by intent (`search_sections`). When several candidates fit, do not
   guess: show the human the top 2 or 3 side by side (`compare_sections`, or the
   `preview` / `thumbnail` URLs) and let them pick.
3. Pull (`get_section`) and drop the markup in. Convert to JSX if needed; it is
   plain classes, no JS.
4. Fill the copy. Each text slot lists its sample and a writing hint; with
   `anchors=true`, target `[data-slot="name"]` directly.
5. For more or fewer items in a list, pass `items=N` when the main group is
   scalable, otherwise clone an occurrence (the `groups` field gives the rule).

Or use `suggest_sections` with a brief to get a full page layout, then
`compose_page` to assemble everything in one call.

## Example

Brief: "a yoga studio for busy parents."

1. `suggest_sections("yoga studio landing page with schedule, pricing and FAQ")` to get a recommended layout.
2. `get_tokens`, set `--color-primary` to the studio's green.
3. Pull each suggested section with `get_section`, review slots.
4. Rewrite all copy using the slot hints.
5. `compose_page` with all section ids to get a standalone preview.

Result: a full landing page that matches the brand, ready to preview or hand off.

## The one rule

Sections are starting points, not locked templates. Rewrite text, add or remove
repeatable items, change the grid, reorder or drop parts. The only thing to keep
is the semantic token classes (`bg-background`, `text-foreground`, `bg-primary`,
`border-border`). They are what keeps every section consistent and restylable
through the token contract.

Full catalog, live previews and the visual editor: https://rifframe.app
API reference: https://rifframe.app/docs/api
