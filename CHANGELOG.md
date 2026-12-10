# Changelog

## 0.6.0 (2026-12-10)

Checked against the FigCraft 0.20.0 source, not by running tools.

- Several agents: `undo`, `redo` and `history {revertTo}` refuse another connection's step; opened files have an owner and `file.close` refuses the others (`figcraft-use`, `figcraft-files`, pointers in `figcraft-bulk-edits`, `figcraft-apply-everywhere`, `figcraft-scripting`).
- `figcraft-scripting`: `timeoutMs`, the UI thread freeze, `get(id, #{depth: 0})`, `find` by `parent` across pages, the last log lines in errors.
- `figcraft-use`: `fill` sizing without auto layout warns, `node.reparent` `keepAbsolute`, the `node.delete` alias and did-you-mean, how the user widens the agent folders.
- `figcraft-files`: `diagnostics` save state, the 30 s auto-save limit, background file loading, documents by name, `copy_between_documents` errors.
- `figcraft-audit-design`: `lint_layout` `depth`, `scope`, `byParent` and skipped overlaps. `figcraft-export-assets`: `contact_sheet` `items`.
- Removed false claims: nothing limits a script's wall-clock time, script maps hold 250 keys.
- README: FigCraft 0.20 or newer.

## 0.5.0 (2026-12-05)

Checked against FigCraft 0.19.0 (73 tools, 22 listed with `--profile core`: 21 plus `more_tools`).

- Connection: plain `figcraft-cli mcp` now follows the ArtCraft Launcher's agents switch and drives the open window; with the switch off it exits unless both `--automation-read-root` and `--automation-write-root` are given (run: `headless mcp requires both ...`). `--attach` is deprecated. `figcraft-use`, `figcraft-files`, the README and the OpenCode skill say so, show the headless command, and drop the `NOT LIVE` claim, which the new build no longer contains.
- `agent_folders`: documented in `figcraft-use` and `figcraft-export-assets` as the way to find where files may be read and written.
- `figcraft-export-assets`: `export_assets` is now the tool that writes a design's images and vectors into a folder, named by content hash, with `dryRun`. The tool that writes layers' saved export settings is `export_by_settings` (the old `export_assets`). Both are covered, and the write-root section follows the agent folders.
- `figcraft-code-connect`: `component_mappings` (which components have code, `unmapped` filter) and `sync_mappings` (`import` and `export` of `figcraft.connect.json`).
- `figcraft-design-to-code`: `design_context` (the designer's own values, with connected instances as code), `compare_design` (a capture of the built page against a frame) and the `implement_design` prompt. `get_design_context` is unchanged for callers (the engine command behind it is now `inspect.codeContext`).
- Tool counts in `figcraft-use`: 73 tools; the core profile hides `agent_folders`, `component_mappings` and `sync_mappings`.
- Not changed: `figcraft-prototype` (no prototype tool changed in this review).

## 0.4.0 (2026-11-12)

- New skills: `figcraft-bulk-edits` (checkpoint, `scope.set` and `lock.set`, batch `assert` and `preview`, `maxAffected`, `changesets`, `check_changes`, `visual_diff`, and recipes for `fill_instances`, `swap_component`, `replace_color` and `command.each`) and `figcraft-copy-and-i18n` (`extract_text`, `apply_text`, `text.pseudoLocalize`). The plugin now has 20 skills.
- Updated: `figcraft-use` (67 tools, the `core` profile and `more_tools`, `maxAffected` and `as`, batch `assert` and `preview`, `get_selection_context`), `figcraft-apply-everywhere` (`maxAffected`, pointer to bulk edits), `figcraft-audit-design` (`fix_contrast`, `check_changes`), `figcraft-boards` (`get_board`), `figcraft-export-assets` (`export_assets`), `figcraft-generate-library` and `figcraft-files` (`design_system_index`), `figcraft-import-html` (grid, absolute positioning, stretched flex rows, `@media` min and max width, `:first-child`, `:last-child`, `:nth-child`).
- Removed claims that are no longer true: no grid or positioning in `import_html`, flex items stretch only in a fixed-height container, no dedicated board read.
- Known from the test runs: `swap_component` with `mapOverrides` did not carry a text override to a renamed layer (the skill says to read it back); `check_changes` and `visual_diff` take a checkpoint's `id` or integer index as `since`, not its name.
- `scripts/check.mjs` accepts digits in skill names.

## 0.3.0 (2026-11-11)

- OpenCode: the repository is also an OpenCode 2 plugin (`opencode/`, root `package.json`). It registers the `figcraft` MCP server and all skills, plus the OpenCode-only skill `figcraft-opencode`. Install with `opencode plugin add github:NourEldinShobier/figcraft-plugin`.
- `scripts/check.mjs` also checks the OpenCode-only skills.

## 0.2.0 (2026-11-08)

- New skills: `figcraft-scripting` (`run_script`) and `figcraft-import-html` (`import_html`). The plugin now has 18 skills.
- Updated: `figcraft-use` (54 tools, `list_commands` paging, `rev` and `ifRev`, `summarize_document`, `#12` and `figcraft://node/12` ids), `figcraft-audit-design` (`lint_layout`, `check_accessibility`), `figcraft-export-assets` (screenshot `marks`, new token formats), `figcraft-design-to-code` (`get_design_context` extras, `get_design_guidelines`), `figcraft-diagram` (`generate_diagram` from Mermaid), `figcraft-files` (`diff_documents`, `summarize_document`).
- Removed claims that are no longer true: no Mermaid import, no touch-target or alt-text check, no `list_commands` limit, no scripting.
- Not covered by a skill yet: the app-restart notice and the 8 MiB result cap.

## 0.1.0 (2026-11-07)

First release: 16 skills (`figcraft-use`, `figcraft-files`, `figcraft-generate-design`, `figcraft-generate-library`, `figcraft-apply-everywhere`, `figcraft-audit-design`, `figcraft-design-to-code`, `figcraft-code-connect`, `figcraft-native-code`, `figcraft-prototype`, `figcraft-motion`, `figcraft-export-assets`, `figcraft-comments`, `figcraft-boards`, `figcraft-diagram`, `figcraft-plugins`).

The MCP server's own changes are in the FigCraft repository's `CHANGELOG.md`.
