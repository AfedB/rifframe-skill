# rifframe-skill

Give your coding agent a design system. 270+ website sections over MCP, one token contract, clean Tailwind out.

![Rifframe demo](assets/rifframe-demo.gif)

[Rifframe](https://rifframe.app) is a catalog of 270+ website sections (hero,
pricing, testimonials, FAQ, features, contact, footer, 33 types). They share one
set of design tokens, so your agent can pull any combination and it stays
consistent: neutral by default, restyled to any brand by overriding a few CSS
variables. Output is plain Tailwind v4 HTML, no JS, no dependencies.

This repo is a skill that teaches your coding agent how to use Rifframe.

## Install

The integration is an MCP server. One endpoint, any MCP client (Streamable
HTTP, no API key during the beta):

```
https://rifframe.app/api/mcp
```

**Claude Code**

```
claude mcp add --transport http rifframe https://rifframe.app/api/mcp
```

**Codex** — `~/.codex/config.toml`

```toml
[mcp_servers.rifframe]
url = "https://rifframe.app/api/mcp"
```

**Cursor** — `.cursor/mcp.json` (same JSON for Windsurf, Cline and most clients)

```json
{ "mcpServers": { "rifframe": { "url": "https://rifframe.app/api/mcp" } } }
```

**VS Code** — `.vscode/mcp.json`

```json
{ "servers": { "rifframe": { "type": "http", "url": "https://rifframe.app/api/mcp" } } }
```

Any other MCP client: point it at the endpoint above. Plain HTTP also works —
the same catalog is a REST API at `https://rifframe.app/api/v1/sections`.

### Claude Code skill (optional)

[`SKILL.md`](./SKILL.md) teaches Claude Code how to search, pull and fill
sections. Drop it into `.claude/skills/rifframe/SKILL.md`. It is a Claude-only
convenience: other clients just connect the MCP endpoint above and prompt the
agent directly.

## What's in the box

### 7 MCP tools

| Tool | What it does |
|---|---|
| `search_sections` | Search by intent in natural language. Returns ids, tags, elements and preview URLs. |
| `get_section` | Fetch one section as Tailwind HTML with typed slots and writing hints. Supports `items`, `anchors`, `surface`. |
| `compare_sections` | Side-by-side thumbnails of up to 4 sections for visual comparison. |
| `suggest_sections` | Given a brief, returns a recommended page layout (ordered section types + ids). Pure scoring, no LLM. |
| `compose_page` | Assemble multiple sections into a single standalone HTML page with CSS inlined. |
| `get_section_thumbnail` | Returns a single section's screenshot as an inline image. |
| `get_tokens` | The CSS variable block every section consumes. Override once, restyle everything. |

### 3 MCP resources

| URI | Content |
|---|---|
| `rifframe://catalog` | Full catalog as JSON (all 270+ sections with metadata) |
| `rifframe://tokens` | CSS token contract as raw CSS |
| `rifframe://sections/{type}/{style}/{name}` | Any section rendered as HTML |

### 3 prompt templates

| Prompt | Use case |
|---|---|
| `build-landing-page` | Step-by-step workflow to build a complete landing page from a brief |
| `build-full-site` | Plan and build a multi-page website with shared nav and footer |
| `add-section` | Find and integrate a single new section into an existing page |

### REST API

The same catalog works over plain HTTP, no MCP needed:

| Endpoint | Method |
|---|---|
| `/api/v1/sections?q=...&type=...&tags=...&scalable=true` | GET |
| `/api/v1/sections/{type}/{style}/{name}?items=N&anchors=true` | GET |
| `/api/v1/sections/batch` | POST |
| `/api/v1/tokens` | GET |
| `/openapi.json` | GET |

Full reference: [rifframe.app/docs/api](https://rifframe.app/docs/api)

## Example

> "Build a landing page for a coffee subscription. Use Rifframe: install the
> tokens, then pull a hero, a features grid, pricing with a toggle, testimonials
> and a footer, and write the copy."

The agent searches by intent, pulls clean Tailwind HTML for each section, and
fills the copy. Every section ends up on-brand and consistent with the others.

For a faster path, try `suggest_sections` with a brief to get a full layout,
then `compose_page` to assemble everything in one call.

## What's behind it

The sections, live previews, the AI copy editor and billing live at
[rifframe.app](https://rifframe.app). This skill is the entry point for agents;
the catalog stays served by the API, so there is nothing to keep updated here.

## License

MIT for this skill. The Rifframe catalog is served by the API and is not
redistributed in this repository.
