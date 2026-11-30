# agentic-design-plugin

Autonomous UI/UX design and design-to-code companion plugin for [Google Antigravity](https://antigravity.google), powered by official **PenPot MCP** and **Sketch MCP** integration.

## Overview
`agentic-design-plugin` hosts the `@coding-design` subagent, enabling bidirectional UI/UX design workflows directly inside Antigravity sessions across both **PenPot** and **Sketch** (with graceful fallback for external tools like Figma or local-only `DESIGN.md` / `assets/` references):
- **PenPot & Sketch Authoring**: Create and update PenPot or Sketch documents, versioned pages, artboards/screens, frames, reusable components/symbols, auto-layout structures, typography, swatches/shared styles, and design tokens.
- **Design Inspection**: Inspect existing PenPot or Sketch designs, extract layout hierarchies, symbol overrides, spacing, color/typography tokens, screenshots, and export design references.
- **Multi-App Auto-Detection & Disambiguation**: Automatically detects the target backend from workspace artifacts (`docs/design/*.penpot`, `docs/design/*.sketch`, `DESIGN.md`, `specification.md` `## Design Resources`) and prompt context, asking strictly **one question** if both or neither backend is indicated.
- **Design Specification Synthesis**: Produce structured `<appDataDir>/brain/<conversation-id>/design-spec.md` artifacts and local repository sync targets (`DESIGN.md`, `assets/`, `docs/design/<resource>.penpot` or `.sketch`) for `@coding-develop`.

## Features
- **Declarative Subagent (`@coding-design`)**: Defined in [`agents/coding-design/agent.md`](agents/coding-design/agent.md) with `enable_mcp_tools: true` and strict read-only workspace source code boundaries (no `edit_file` or `run_command`).
- **Progressive Skill (`coding-design`)**: Workflow runbook in [`skills/coding-design/SKILL.md`](skills/coding-design/SKILL.md).
- **Dual-Mode Relay Protocols**: Supports both Standalone Mode (`ask_question` / `RequestFeedback=True`) and Subagent Mode (`[QUESTION_RELAY_REQUEST]` / `[ARTIFACT_APPROVAL_REQUEST]` via `send_message`) to prevent 60-second subagent timeouts.
- **Cross-Plugin Integration**:
  - Archives approved designs under `agentic-obsidian/designs/` via `@coding-document` when `agentic-project-documenting-plugin` is installed.
  - Supports optional handoff to `@coding` in Standalone Mode when `agentic-coding-plugin` is installed.

## PenPot & Sketch MCP Configuration

PenPot and Sketch MCP servers are configured externally in your Antigravity `mcp_config.json` (rather than bundled in this repository) using configurable HTTP/SSE endpoints:

```json
{
  "mcpServers": {
    "penpot": {
      "serverUrl": "${PENPOT_MCP_URL:-http://localhost:4401/mcp}"
    },
    "sketch": {
      "serverUrl": "${SKETCH_MCP_URL:-http://localhost:31126/mcp}"
    }
  }
}
```

### Environment Variables
- `PENPOT_MCP_URL` *(optional)*: Override the default PenPot MCP endpoint (`http://localhost:4401/mcp`).
- `SKETCH_MCP_URL` *(optional)*: Override the default Sketch MCP endpoint (`http://localhost:31126/mcp`).
- **Stdio (`npx`) Alternative**: If your local setup uses a stdio MCP package instead of HTTP/SSE, configure the corresponding entry in your Antigravity `mcp_config.json` with a `command`/`args` entry using `npx` (avoiding hardcoded machine-local paths).

### External & Local-Only Fallback
If your project uses an external design tool without a configured MCP server (such as Figma) or relies purely on local design artifacts (`DESIGN.md`, `assets/`), `@coding-design` supports an external/local-only fallback workflow without failing on missing MCP servers.

## Installation & Activation

```bash
# Enable in Antigravity session:
agy plugin enable agentic-design-plugin
```

## Testing

Run the offline contract test suite via `uv`:

```bash
uv run pytest
```

## License
This project is licensed under the [MIT License](LICENSE).
