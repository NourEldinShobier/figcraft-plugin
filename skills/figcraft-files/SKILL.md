---
name: figcraft-files
description: Create, open and save FigCraft files, work in several documents at once, copy layers between files, summarize a file, and use versions (checkpoint, compare, diff, restore). Explains headless vs attached and auto-save. Use when the user says "new file", "open this .figcraft", "save", "work in two files", "copy this screen to the other file", "make a checkpoint", "go back to the earlier version" or "what changed since".
---

# figcraft-files

Read figcraft-use first for the tool basics. This skill covers documents, saving and versions.

## Headless vs attached

`diagnostics` tells you which one you have.

- Attached (`attached: true`): the MCP server drives the open FigCraft window (through the ArtCraft Launcher's agents switch, or the deprecated `--attach`). Edits show live. When the server attaches it switches the app's auto-save on if it was off (unless `FIGCRAFT_MCP_NO_AUTOSAVE=1`), so changes reach files that already have a path (docs/mcp.md; not run here, no window was open).
- Headless (`attached: false`): no window. The server holds an in-process engine with one untitled document. Edits change that copy only and are lost when the server stops unless you save. `diagnostics` says so in `backend`: save the file and let the window reload it.

Saves and opens are confined to the folders `agent_folders` returns (figcraft-use, Connection and folders); a path outside them fails with `automation path rejected`.

Auto-save only writes files that have a path. A new untitled document must be saved once with a path before anything is persisted. In the window, each edit restarts the 3 s wait, but a file is written at the latest 30 s after its first unsaved change.

`diagnostics` lists per document `owner`, `untitled`, `hasFile`, `saved` (has a file and no unsaved changes), `dirty`, `changedOnDisk`, `lastSaved` and `autoSaveNote`. The note says when auto-save skips an untitled file, or when the file is outside your write folders: `save_file` is refused there, but the window's own auto-save may still write your edits to it. `lastSaved` is null for a file outside your folders.

## Create and save

```json
{"command":"file.new","params":{"name":"Second"}}
```
via `run_command` makes a new document and (in the headless run) makes it the active one. `file.newFromTemplate {template}` builds one from `template.list` (ids such as `mobile-app`, `landing-page`, `dashboard`, `design-system`, `wireframe-kit`, `social-posts`). `file.newBoard` makes a board.

```json
{"path":"C:/work/app.figcraft"}
```
as `save_file` arguments saves the document. Confirmed:
- `save_file {}` on a never-saved document fails: `the file has no path yet: pass path`.
- After the first save, `save_file {}` saves to the same path. The document's name becomes the file name (`l1`).
- `run_command {"command":"file.saveAs","params":{"path":"C:/work/copy"}}` adds `.figcraft` when the path has no extension and returns `{bytes, path}`.
- A `.fig` path writes an experimental export copy and returns `warnings`.
- If another program changed the file on disk, `file.save` is refused until you pass `overwrite: true` (docs); check `changedOnDisk` in `diagnostics` first.
- `file.saveAs` and `file.save` with a path onto another existing `.figcraft` that holds saved versions or branches are refused (saving would delete them) until you pass `overwrite: true`. Choose another path, or pass it only when replacing them is intended.

## Open files

```json
{"path":"C:/work/app.figcraft"}
```
as `open_file` arguments opens `.figcraft`, `.json`, `.fig`, `.sketch`, `.svg` or an image. The result has an `opened` block: `{id, index, summary: {name, pages, layers, images}}`. Use that `id` as `document`.

Confirmed headless behaviour: `open_file` adds the file as a new document but did not switch the active one. The following `create_node` without `document` still went into the old untitled document. Always pass `document` (or call `use_document`) right after opening.

With an attached app, `open_file` opens the file in a background tab and makes it the target document, leaving the user's tab alone. `open_file {focus: true}` also switches the window to it (docs). The window loads a new file in the background. If `open_file` times out, the file may still be loading: `inspect_ui` lists it under `opening`, and asking again waits for the same load and returns the same `id`. If the user cancels it, the call fails.

## Several documents

List them: `run_command {"command":"doc.list","params":{}}` returns `[{index, id, name, dirty, active}]`. Ids are per document and layer ids repeat across documents, so name the document in every call.

```json
{"document":2,"where":{"name":"Home"},"props":{"name":"Home v2"}}
```
for `set_properties`. These tools take `document`: `run_command`, `batch`, `create_node`, `set_properties`, `inspect_document`, `get_node`, `select`, `find_nodes`, `get_nodes`, `contact_sheet`, `export`, `screenshot`, `save_file`, `undo`, `redo`, and the version tools. A `document` is an id from `doc.list` (number or text), an open file's path, or its name when only one open file has it (for a shared name the error lists their ids).

Set a default: `use_document {"document":1}` makes later calls without `document` act on 1 (confirmed: `find_nodes` then found only layers of document 1). `use_document {"document":null}` clears it and calls go back to the file in front. `diagnostics` shows `target`. If the target file is closed, reloaded or reverted, or the app restarts (document numbers start over), reads go on in the file in front with a notice and the next write is refused once, naming the document. Choose a file again with `open_file` or `use_document`, or pass `document`; repeating the write as it is lands in the file in front.

Run one call in every file:

```json
{"type":"FRAME","documents":"all"}
```
for `find_nodes` returns `{documents:[{document,name,ok,result}], total}`. `set_properties`, `run_command` and `get_nodes` take `documents` too. Use `dryRun` first when you change many files.

Copy layers: 

```json
{"from":1,"to":2,"where":{"name":"Home"},"x":300,"y":0}
```
for `copy_between_documents` returns `{copied, newIds, from, to}`. `x` and `y` are page coordinates of the pasted top-left and must be given together. The originals stay; `parent` (a layer in `to`) pastes into a frame. More than 200 layers is an error. Errors from either file start with `source document N:` or `target document N:`. The copy buffer is shared, so do not run two copies at the same moment from different agents.

To copy a whole page, pass `page` (a page id of `from`, from `page.list`) instead of `ids`/`where`, optionally with `name`; not with `parent`, `x` or `y`. It runs `page.copy` in `from` and `page.paste` in `to`, copies layers, colour, guides, flows, prototype settings and timeline, and adds a new page after the one `to` shows, which `to` then shows. Returns `{page, from, to}`. In one file, `page.copy` / `page.paste` and the page duplicate command do the same. A layer link `figcraft://node/<id>?file=<path>` names the file too; `node.open` opens it and goes to the layer.

## Closing and ownership

`run_command {"command":"file.close","params":{},"document":2}` closes a file. On a file you opened, unsaved changes need `force: true`, which discards them. `file.revert` and a forced `file.close` are refused when the unsaved changes are the user's: run `file.save` first or leave the file open.

- A file you open or create belongs to your connection (`owner` in `diagnostics`). `file.close` on a file another connection opened is refused, naming it, even with `force`.
- A file the user opened is closed by an agent only while it has no unsaved changes, even with `force`. The user opening an agent's file again takes it over.
- `{"ifIdle":true}` closes only a file with no unsaved changes that the user has not worked on, and returns `{closed, reason?}`; a file it keeps is no longer yours.
- When your connection ends, the clean files you opened and the user did not edit or open are closed. The rest stay open with no owner. A killed server leaves its files open and owned.
- A call that names a closed file by its id says who closed it: `this client closed it`, `it was closed by the user` or `it was closed by another client (...)`.

## Outside folders, disk conflicts, closed files

- `open_file {reload: true}` and `file.revert` can re-read a file outside your folders only if it is already open with no unsaved changes. The person adds folders in Preferences > AI agents.
- Auto-save never overwrites a newer file on disk. The app shows "Changed on disk" with "Reload" (asks before discarding unsaved changes) or "Keep mine as a copy" (`<name> copy.figcraft`).
- The error for a call on a closed document id ends with `; its file was <path>` when the path is readable; agents get it only when confined to folders.

## Versions

Versions live inside the file and persist once the file is saved.

1. `checkpoint {"name":"before-restyle"}` returns `{id, name, time}`. The id is a hash string; keep it.
2. Make changes.
3. `compare_version {"id":"<id>"}` returns `changed: [{name, changes:[{properties:[{property,before,after,text}]}]}]`. Confirmed: a width change shows `width 200 → 400`. Pass `node` to compare one top-level frame. At most 50 frames.
4. `restore_version {"id":"<id>"}` is refused with `pass confirm: true`. With `confirm: true` it replaces the design, as one undo step. The engine first saves the replaced state as an `Autosave` version (`auto: true` in `list_versions`), so a restore can itself be undone with `undo` or by restoring the Autosave.
5. `list_versions {}` lists them oldest first (default 30).

A checkpoint does not write the file; call `save_file` for that.

## Orient and diff

`summarize_document {"budgetTokens":2000}` is the first read in an unfamiliar file. It returns `counts` (pages, layers, components, instances, styles, variables), per page the top-level frames with `w`, `h`, `kids`, `layers` (the current page first), the largest text as `headings`, repeated element `families`, and `drill`, a list of the next calls. It fits the budget (100 to 50000) by showing less: `level` rises (0 is the most detail), `moreFrames`, `morePages`, `moreHeadings` and `moreFamilies` count what was left out, and `overBudget` is set if even the smallest level does not fit. With `budgetTokens: 300`, a six-layer file still listed its frame and heading.

`design_system_index` is the matching read for the design system: components, styles and variables with usage counts (figcraft-generate-library).

For the new problems and the changed frames since a checkpoint, use `check_changes` and `visual_diff` (figcraft-bulk-edits); their `since` is the version `id` or its integer index from `list_versions`, not the name.

`diff_documents` compares structure across files or versions, read-only:

```json
{"version":"1a1b494164a"}
{"a":1,"b":2,"limit":50}
```

- `version` (an id from `list_versions`) against the current file: layers match by id. Result: `counts {added, removed, moved, changed}`, `changed: [{id, path, type, changes: [{prop, old, new}]}]` (a rename and a width change on one frame came back as `name` and `width` rows), `added`/`removed` (top layer of each subtree, with a `layers` count), `moved: [{from, to}]`, `identical`.
- `a` and `b` (document ids from `doc.list`; `b` defaults to the file in front) compare two files: layers match by page and name path. `changed` rows then carry `idInA`.
- At most 8 properties per layer (`moreProps`), values clipped to 80 characters, `limit` 50 by default (max 1000) with `truncated`. Z-order changes are not reported. For every property of one frame use `compare_version`.

Without MCP, `figcraft-cli visual-diff OLD NEW [--match name|key] [--sheet changed.png]` compares the top-level frames and sections of all pages of two files by pixels and prints `{unchanged, changed:[{name,changedPercent}], added, removed}`, plus `ambiguous` (duplicate names or keys), `unkeyed`, `skipped`, `sheets` when relevant. 21 frames per sheet (`changed.png`, `changed-2.png`). Exit 0 even when frames differ.

## Procedure for a typical task

1. `diagnostics`: attached or headless, which documents are open, `dirty`.
2. Open or create, note the `id`.
3. `checkpoint` before a large edit.
4. Edit with `document` set. Verify with `get_nodes` and `screenshot` (figcraft-use).
5. `save_file` with a path. Check `diagnostics` shows `dirty: false`.

## Pitfalls

- Layer ids repeat across documents; a call without `document` hits the target or the active file.
- `doc.list` and `diagnostics` hide the file path from agents (`path: null`), so keep paths you opened yourself.
- `screenshot {window:true}`, `pointer`, `key` and `type_text` always use the file in front, not the target.
- The docs say headless `open_file` activates the file; the headless run did not. Do not rely on either.
- `restore_version` replaces the whole design, including work done after the checkpoint. Run `compare_version` first.
