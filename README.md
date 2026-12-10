# FigCraft plugin for Claude Code and OpenCode

Twenty skills that teach an AI agent to design with [FigCraft](https://github.com/NourEldinShobier/figcraft) through its MCP server: build screens and design systems, carry a change to the same element on every screen, run large edits with checkpoints and checks, translate copy, audit tokens and contrast, link components to code, and more.

Every example in the skills was run against FigCraft's real engine (a headless MCP session). Where FigCraft cannot do something, the skill says so.

## Install

1. Install FigCraft (0.20 or newer) and register its MCP server. Either turn on the ArtCraft Launcher's agents switch for FigCraft and register the plain command, which then drives the open FigCraft window:

   ```bash
   claude mcp add figcraft -- figcraft-cli mcp
   ```

   or run a headless session confined to two folders (without the switch, plain `figcraft-cli mcp` exits with `headless mcp requires both --automation-read-root and --automation-write-root`):

   ```bash
   claude mcp add figcraft -- figcraft-cli mcp --headless --automation-read-root DIR --automation-write-root DIR
   ```

   `--attach PORT` still works but is deprecated. In either mode the agent's `agent_folders` tool names the folders it may read and write.

2. Add this plugin:

   ```
   /plugin marketplace add NourEldinShobier/figcraft-plugin
   /plugin install figcraft@figcraft
   ```

Skills refer to tools by bare name (`find_similar`, `run_command`), so they work whatever name the server is registered under. The skills were last run against FigCraft 0.19.0 (73 tools; 21 plus `more_tools` with `--profile core`); the 0.20.0 changes were checked against its source only.

## Skills

| Skill | Use it to |
|---|---|
| `figcraft-use` | Foundation: tools and tool profiles (`--profile core`, `more_tools`), how the server connects and `agent_folders`, coordinates, ids vs selection, `batch` with assert and preview, `dryRun`, undo, the verify loop |
| `figcraft-files` | Create, open and save files; several documents at once; summarize a file; versions, checkpoints and diffs |
| `figcraft-generate-design` | Build a screen or page with auto layout, real text, styles and components |
| `figcraft-generate-library` | Build a design system: variables, modes, styles, components, variants; read it back with `design_system_index` |
| `figcraft-apply-everywhere` | Carry a change to the same element on other screens or files, previewed first |
| `figcraft-audit-design` | Find literal colours that should be tokens, contrast (and fix it with `fix_contrast`), tap targets, alt text, overlaps, misalignment, overflow, icon and name problems |
| `figcraft-bulk-edits` | The safe loop for large edits: checkpoint, scope and locks, preview, `maxAffected`, `check_changes`, `visual_diff`, changeset revert; `fill_instances`, `swap_component`, `replace_color` |
| `figcraft-copy-and-i18n` | Extract all copy, write translations back with fit checks, pseudo-localize to stress layouts |
| `figcraft-design-to-code` | Implement a frame as code that reuses linked components and tokens: `get_design_context` and `design_context`, and check the built page with `compare_design` |
| `figcraft-code-connect` | Link components to code, see them with `component_mappings`, move them to and from `figcraft.connect.json` with `sync_mappings`, and publish them |
| `figcraft-native-code` | SwiftUI, Jetpack Compose and Flutter output, and pushing native UI into a design |
| `figcraft-prototype` | Wire flows and interactions, and read them back |
| `figcraft-motion` | What FigCraft can say about motion today, and how to turn it into code |
| `figcraft-export-assets` | Export images, SVG, saved export settings in one call (`export_by_settings`), content-named images and vectors for a code project (`export_assets`), source code and tokens (CSS, DTCG, Tailwind, Style Dictionary, Swift, Kotlin, Android); screenshots with numbered marks; contact sheets |
| `figcraft-comments` | Work through review comments: fix, reply, resolve |
| `figcraft-boards` | Whiteboard boards: sections, stickies, shapes, connectors, tables; read a board with `get_board` |
| `figcraft-diagram` | Draw flowcharts, sequence diagrams and ERDs from Mermaid, or architecture diagrams by hand |
| `figcraft-plugins` | Write, import and run FigCraft plugins |
| `figcraft-scripting` | Loops, conditions and bulk edits with `run_script`, one undo step, rolled back on error |
| `figcraft-import-html` | Turn static HTML and CSS (flex, grid, absolute positioning, media queries) into layers, with warnings for what is dropped |

## OpenCode

The same skills and the FigCraft MCP server also install into [OpenCode](https://opencode.ai) 2 from this repository. Add it to your OpenCode config (`~/.config/opencode/opencode.json`):

```json
{ "plugins": ["github:NourEldinShobier/figcraft-plugin"] }
```

or run `opencode plugin add github:NourEldinShobier/figcraft-plugin`. For a local clone use its folder path instead (`"plugins": ["D:/path/to/figcraft-plugin"]`).

The plugin (in `opencode/`) registers an MCP server named `figcraft` that runs plain `figcraft-cli mcp` (which needs the ArtCraft Launcher's agents switch on for FigCraft; otherwise set `FIGCRAFT_READ_ROOT` and `FIGCRAFT_WRITE_ROOT`, which the plugin passes as `--automation-read-root` and `--automation-write-root`, or give `command` the headless array below) and every skill under `skills/`, plus `figcraft-opencode`, a short skill about OpenCode tool names (`figcraft_find_similar`). Options, given as `{"package": "...", "options": {...}}`:

| Option | Meaning |
|---|---|
| `command` | Path to `figcraft-cli`, or a full command array such as `["C:/path/figcraft-cli.exe", "mcp", "--headless", "--automation-read-root", "DIR", "--automation-write-root", "DIR"]`. Default: `FIGCRAFT_CLI`, then `%LOCALAPPDATA%\Programs\FigCraft\figcraft-cli.exe`, then `figcraft-cli` on PATH |
| `environment` | Extra environment variables for the server |
| `mcp` | `false` skips the MCP server |
| `skills` | `false` skips the skills |

An MCP server called `figcraft` that you configured yourself is left alone. Check with `opencode api GET /api/skill` and `opencode api GET /api/mcp`.

## Develop

```bash
node scripts/check.mjs
```

checks every `skills/*/SKILL.md`: front matter, description length, body length, no `mcp__` prefixes, no broken links. Skills are written against the tools and command ids of the FigCraft build they were tested with; run an example before changing it.

## Licence

MIT OR Apache-2.0, at your option. See `LICENSE-MIT` and `LICENSE-APACHE`.
