---
name: figcraft-use
description: Foundation for driving FigCraft through its MCP tools: which tool to pick, tool profiles, coordinates, auto layout, ids vs selection, where/list/dryRun, batch with $ref, assert and preview, undo, checkpoints, cheap reads and the verify loop. Use when the user asks to create, edit, inspect or fix anything in a FigCraft file, or before using any other figcraft skill.
---

# figcraft-use

FigCraft has no JavaScript execution tool like Figma's `use_figma`; for loops and conditions use `run_script` (Rhai, see figcraft-scripting). The server lists 73 tools (`--profile core` lists 21 plus `more_tools`, see Tool profiles); the generic ones are `create_node`, `set_properties`, `find_nodes`, `get_node`, `get_nodes`, `screenshot`, `batch` and `run_command`. Every menu item, panel action and shortcut is a command with an id (`node.set`, `layout.add`, `comment.reply`). Find ids with `list_commands`, run them with `run_command` or `batch`.

## When to use

Any read or write on a FigCraft document. The other figcraft skills assume you know this one.

## Picking a tool

| Need | Tool |
|---|---|
| Which commands exist | `list_commands {"filter": "layout.", "limit": 50, "offset": 0}` (default 400 per page; a note says how many are left) |
| Orient in an unfamiliar file | `summarize_document` (counts, frames per page, headings, repeated families, within `budgetTokens`); `design_system_index` for components, styles and variables with usage counts (figcraft-generate-library) |
| What the user means by "this" | `get_selection_context` (selected layers, their parents with siblings, family twins, bound variables, open comments) |
| Many layers or screens at once | figcraft-bulk-edits first |
| One new layer | `create_node` |
| Change layers | `set_properties` with `ids`, `where` or `list` |
| Anything else (components, variables, styles, comments, pages) | `run_command {command, params}` |
| Loops, conditions, bulk edits in one undo step | `run_script` (figcraft-scripting) |
| Several steps as one undo step | `batch` |
| Find layers | `find_nodes` (ids; `details: true` adds geometry) |
| Outline of many layers | `get_nodes` |
| One layer in full | `get_node {id, depth, fields}` |
| Look at it | `screenshot {ids, scale}`; `contact_sheet` for many frames |
| Backend, open files, dirty state | `diagnostics` |
| Folders you may read and write | `agent_folders` (see Connection) |

`find_nodes`, `get_nodes`, `contact_sheet`, `get_selection` and `diagnostics` never change the selection or the view. Prefer them for reads.

## Rules that cause most mistakes

1. Coordinates: x right, y down, page units. `create_node` and `set_properties` take x/y relative to the parent (page coordinates when there is no parent). `absoluteBounds` in results is in page coordinates. Confirmed: a chip at x 10, y 20 in a frame at 500, 300 reports `absoluteBounds` x 510, y 320.
2. Ids are integers and belong to one document. Anywhere an id is accepted you can also write `"#12"` or `"figcraft://node/12"` (both ran); a link can name the file: `figcraft://node/12?file=<path>` (`node.open` opens it). Two open documents can both have a layer 2. Pass `document` whenever more than one is open.
3. Children of an auto layout frame are placed by the layout. Set `layout`, `gap`, `padding`, `mainAlign`, `crossAlign` (`min|center|max|baseline`) and `sizingH`/`sizingV` (`fixed|hug|fill`) instead of x/y. `crossAlign: "stretch"` is rejected; make the children `sizingH: "fill"`. `fill` on a layer whose parent has no auto layout takes the parent's width or height once, stays Fixed and returns a warning; directly on the page it is refused. `node.reparent` keeps an absolute layer absolute; pass `keepAbsolute: false` to have it join the new parent's auto layout.
4. A frame created with `layout` and no size is a fixed 100 px frame. Pass `sizingH` and `sizingV` as `"hug"` to wrap content.
5. New layers become the selection, and commands without `ids` act on the selection, which may be the user's. Always pass `ids`, `where` or `list`. Add `keepSelection: true` to leave the user's selection alone.
6. Colours are `"#RRGGBB"` or `"#RRGGBBAA"`. `fill: "none"` removes a fill.

## Style props in create_node

Style keys can sit beside `type` or inside `props`. Confirmed call:

```json
{"type":"frame","name":"Card","x":100,"y":80,"width":320,"height":200,"fill":"#FFFFFF",
 "props":{"layout":{"mode":"vertical"},"gap":12,"padding":16}}
```

`layout.mode` is `vertical`, `horizontal` or `grid`. `padding` takes a number or `[top,right,bottom,left]`. Text:

```json
{"type":"text","parent":2,"text":"Hello","props":{"fontSize":24,"fontStyle":"Bold","fill":"#0F172A"}}
```

Default text is Inter 12 px black. `fontStyle` names are style names such as `Regular`, `Semi Bold`, `Bold`.

## where, list and dryRun

`where` takes the `node.find` filters: `root`, `name`, `nameRegex`, `nameGlob`, `type`, `text`, `component`, `fill`, `stroke`, `width`, `height`, `parent`, `variant`, `limit`. Types are upper case: `FRAME`, `TEXT`, `RECTANGLE`, `COMPONENT`, `INSTANCE`.

Preview every bulk edit:

```json
{"where":{"type":"TEXT"},"props":{"fontSize":24},"dryRun":true}
```

It returns `{dryRun, matched, ids, wouldChange}` and changes nothing. Send it again without `dryRun`. A `where` with no match is an error and nothing changes.

Save a set once and reuse it: `run_command {"command":"list.save","params":{"name":"labels","where":{"type":"TEXT"}}}` returns `{name, ids}`; then `set_properties {"list":"labels","props":{"fontSize":20},"quiet":true}`. Related commands: `list.get`, `list.delete`, `list.all`.

`node.adjust` changes by amounts: `{"command":"node.adjust","params":{"where":{"name":"Chip"},"dy":10}}` moved two chips from y 20 to y 30. Layers a property does not apply to are listed in `skipped`.

`nameNot` (a glob or `{regex}`, no look-around) excludes names in `node.find` and `where`.

## Upsert, viewBox, icons, ink gaps

- `node.upsert {key, type, parent?, replaceChildren?, ...}` creates a layer by key or updates it in place (id, position and comments kept). `replaceChildren` swaps its children and reports `deletedCount`; without it children stay. A wrong type is an error. On update `parent`/`index` are ignored and `points`/`closed` are refused.
- `viewBox: [x,y,w,h]` on `node.create` and `vector.create`: `x`/`y` is the box's top left, `width`/`height` scale the box, stroke width stays.
- `icons.insert` takes `parent`, `strokeWeight`, `size`, `x`, `y`. `x`/`y` is the box's top left (not the centre), relative to `parent`.
- `icons.addLibrary {folder, id}` copies a folder's `.svg` files (no links; 256 KB each, 64 MB, 10000 files; names a-z, 0-9, `-`, others skipped). The same id replaces; `icons.removeLibrary {id}` deletes it.
- `measure.ink {ids? | where, tolerance?}` returns `{results:[{id,left,right,top,bottom,unequal}]}`: visible ink gaps from each frame edge, excluding the frame's fill, stroke and effects.

## batch and $ref

`batch` runs its steps as one undo step, all or nothing. Name a step with `as`, then write `{"$ref":"name"}` where a later step needs its id. This builds a tree without guessing ids:

```json
{"label":"Card","commands":[
 {"command":"node.create","as":"card","params":{"type":"frame","name":"Card","width":240,"props":{"layout":{"mode":"vertical"},"gap":8,"padding":16,"fill":"#FFFFFF"}}},
 {"command":"node.create","params":{"type":"text","parent":{"$ref":"card"},"text":"Ada","name":"Name"}},
 {"command":"node.create","as":"btn","params":{"type":"frame","name":"Button","parent":{"$ref":"card"},"props":{"layout":{"mode":"horizontal"},"padding":8,"fill":"#2563EB"}}},
 {"command":"node.create","params":{"type":"text","parent":{"$ref":"btn"},"text":"Follow","name":"Label"}}]}
```

The result is one `{id}` per step. In a batch the create command is `node.create`. `{"$ref":"copy","field":"ids/0"}` reads another key of a result, such as the first copy from `edit.duplicate`.

Rollback, confirmed: a batch whose second step targets a missing layer fails with `step 1 (node.set): no such node 99999 (the whole batch was rolled back: nothing changed)`, and the rectangle created in step 0 does not exist afterwards. With `"onError":"continue"` the failing step is reported with `ok:false` and the others stay applied. `quiet: true` returns only `{ok, count, failures?}`.

Two more batch features (details and runs in figcraft-bulk-edits). A step `{"assert":{"contrast":{"root":2}}}` checks the document after the earlier steps and rolls the whole batch back when it is false (kinds: `noOverflow`, `noOverlap`, `contrast`, `count`, `exists`, `none`). `"preview":true` runs the batch, returns the `diff` of what it would change, and rolls it back.

## Undo, history, checkpoints

- `undo` and `redo` step through history. One batch is one undo step.
- The history is one stack per file. `undo` or `redo` of a step made by another agent connection is refused, naming it; ask it, ask the user to undo in the window, or revert a changeset you recorded (`changesets`, figcraft-bulk-edits). The user's steps are not protected: your `undo` can revert them, so pass `ifRev`. This check is skipped in live sessions.
- `history {limit}` lists steps with `label` and `changedIds`. `history {revertTo: n}` goes back several steps at once, and is refused when one of them is another agent's.
- `checkpoint {name}` saves a named version before a big change. `restore_version {id, confirm: true}` returns to it (see figcraft-files).

## Cheap reads

```json
{"type":"TEXT","details":true}
```
for `find_nodes`, and
```json
{"where":{"name":"Card"},"depth":2}
```
for `get_nodes`. `get_nodes` returns `name,type,x,y,width,height` and `childCount` per layer; `fields` changes the list. `get_metadata {nodeId}` returns a short XML outline. `get_node {id, fields:["name","width"]}` avoids the full dump. `contact_sheet {where:{type:"FRAME"}}` renders up to 64 frames on one numbered PNG. `find_similar {id}` lists layers that look like the same element.

## Verify loop

After every write:
1. `get_node` or `get_nodes` with `fields`: check sizes, parent and `sizing`.
2. `run_command {"command":"inspect.overflow","params":{}}`: `total: 0` means nothing overflows its frame.
3. `screenshot {"ids":[4],"scale":0.5}` of the frame you changed, not the whole page.
4. For text, `check_contrast {}` returns `{checked, passed, failures}`.

## Connection and folders

`diagnostics` says which backend answers. `attached: true` means the FigCraft window is driven and edits show live. `attached: false` is a headless session: no window, one untitled document, edits live in this process until `save_file`.

How the server is started decides this (docs/mcp.md, which also shows the client setup):

- `figcraft-cli mcp`, after the ArtCraft Launcher's agents switch is turned on for FigCraft, sends each call to the open window. If the window is closed, the app's *When FigCraft is closed* preference decides: start it, run headless, or return an error. `--when-closed launch|headless|error` overrides that.
- `figcraft-cli mcp --headless --automation-read-root DIR --automation-write-root DIR` always runs headless. Plain `figcraft-cli mcp` with the switch off refuses to start (it prints `headless mcp requires both --automation-read-root and --automation-write-root`, run here), and a client then reports that the server failed to connect.
- `--attach PORT` still works but is deprecated.

Files you read or write must sit inside folders the session allows; anything else fails with `automation path rejected: ...`. Call `agent_folders {}` first when a path is needed: it returns `{read_folder, write_folder, confined}` (ran headless: both folders came back and `confined` was true). A direction with no folder is `null`.

Only the user widens these folders: in the window under Preferences > AI agents; for a headless session with more `--automation-read-root` / `--automation-write-root` flags (each repeatable); for an app started with those flags, by restarting it with more. Every write folder is writable by every agent, so ask for the project folder, not a parent such as the home folder.

## Tool profiles

`--profile core` (or `FIGCRAFT_MCP_PROFILE=core`; the flag wins, the default is `full`) lists 21 tools with short descriptions, plus `more_tools`. Calling a hidden tool is an error that says how to enable it ("tool check_contrast is hidden in the core profile ..."). `more_tools {"filter":"text"}` lists the hidden ones, one line each. Hidden tools include `agent_folders`, `component_mappings` and `sync_mappings`. Many hidden tools are also engine commands, so `run_command` still reaches them (`lint.layout` ran in the core profile; `codeConnect.import` and `inspect.compare` exist as commands, but no command named after `component_mappings` was found). The profile is set when the server starts; the skills name tools as in `full`.

## Write guards

Every write tool takes `maxAffected` (default 200 layers; a bigger change is refused until you narrow it or pass `confirm: true`) and `as` (an owner label, for layers locked with `lock.set`). `scope.set` fences the agent to chosen layers. See figcraft-bulk-edits.

## Stale reads: rev and ifRev

`get_node`, `inspect_document`, `find_nodes` and `get_selection` put a `rev` at the top of their result. Pass it back as `ifRev` on `set_properties`, `run_command`, `batch`, `create_node`, `propagate_change` or `run_script`. If anything changed the document since (you, the user, another agent, even undo), nothing is applied and the error reads `stale: you read revision 1, the document is at 2 (1 command since); nothing was changed. latest undo steps ...`. Re-read and retry. A successful guarded `set_properties` returns the new `rev` to chain the next write. The counter also moves on selection and view commands, so a stale error can be a false alarm; it never lets a stale write through. `ifRev` cannot be combined with `documents`.

## Pitfalls

- `list_commands` pages: `limit` and `offset` walk past the first 400, and a `filter` narrows first.
- An unknown command id is refused, with `did you mean ...?` when a real id is close. `node.delete` is an alias of `edit.delete`.
- `diff_documents` and `compare_version` show what changed since a version (figcraft-files).
- `screenshot` takes `ids`, not `where`. Resolve ids with `find_nodes` first.
- A bad value fails the call and changes nothing: `node.set` with `x: "bad"` returns `x must be a number`.
- A server without a window is headless: `diagnostics` shows `attached: false` and edits live in memory until you save (figcraft-files).
- Loops and conditions need `run_script` (figcraft-scripting), or `command.each` for one command over many layers (figcraft-bulk-edits); a fixed list of steps is a `batch`. `batch` has no loops: repeat structure with `edit.duplicate` and `node.adjust`.
