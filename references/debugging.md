# Debugging: the mutation log and the live page

Two ends of a running app. `scripts/mutlog.py` reads what the backend wrote to the
instance database; the Node scripts in `scripts/devtools/` watch and drive the app's
page in a running Sobamail Desktop. Both start from the instance id.

## Finding the instance

The **instance id** is 26 base32hex digits (a system app's is longer: the App Store's
`5K2OAGTONP2DNBDI133IMSSJ2OZ1` has 28). It ties the two ends together:

- On disk, `<profile>/apps.db` has `instances(instid, owner, appid, appname, rhash,
  ahash, icon, blobs, mode)`, and the instance's database is
  `<profile>/apps/data/<instid[0:2]>/<instid[2:]>/main.db` (Linux profiles live in
  `~/.local/share/Soba/<profile>/m-<id>/`). A `_main.db` next to it is a database the
  runtime keeps for itself, not app state.
- In the client, it is the first label of the page URL's host,
  `soba://<instid>.<replica>.instance/` (lower case there; the scripts take either
  case; `<replica>` names the mailbox). `pages.mjs` reads it out of every open page.
  Never go by a page's title: two accounts' windows of one app share it. DevTools' own
  page and browser ids change whenever Sobamail restarts; the instance id doesn't.

`scripts/mutlog.py <profile>` lists the instances from `apps.db`; `--app <appid>` or
`--instance <instid>` picks one and prints its log decoded (payloads through the
`msgpack` package when it is installed, hex otherwise). Open databases read-only
(`sqlite3 -readonly`, or `file:...?mode=ro` from Python); the app may be running.

## The mutation log (`_soba_mut1`)

Observed in live instance databases. The developer docs describe the mutation as it
travels (the Replication SMC, https://sobamail.com/docs/ref/smc/), not these tables;
the column meanings below come from the schema, its triggers, and decoded rows. Where
a meaning is inferred rather than stated it says so.

### Tables in an instance database

| table | purpose |
|---|---|
| app tables (`person`, `folders`, `attr`, ...) | materialized state, generated from `soba.schema.table` (shape: app-anatomy.md, Declaring tables) |
| `_soba_mut1` | the mutation log, one row per mutation |
| `_soba_mut1_parent` | normalized parent edges `(m, n, psha512)` split out of `psha512` by trigger |
| `_soba_mut1_lww` | `(m, t, c, v)`: the lww key each mutation claims; `c` is a column name or JSON array of columns, `v` the value or JSON array; UNIQUE over `(t, c, v)` is how last-write-wins and dedup are enforced |
| `_soba_mut1_delcache` | `(m, pk, t, c, v)`: lww keys of deleted rows, so a later insert can link to the delete |
| `_soba_mut1_seq` | integers 0..N used by the triggers to slice `psha512` |
| `_soba_attr` | `(k, v)` instance attributes (empty on the instances inspected) |
| `_soba_peers` | `(addr)` collaborators of a shared instance |

A table dropped from the declarations stays in the file, so an unknown table in a
live database is not necessarily a bug.

### `_soba_mut1` columns

| column | meaning |
|---|---|
| `id` | local insertion order |
| `l` | depth in the DAG: max parent `l` + 1, 0 for roots. Set and frozen by triggers |
| `op` | `i` insert, `d` delete, `u` update |
| `status` | bitfield. Trigger `_soba_mut1_check_i` requires that a mutation with odd status has only odd-status parents, so bit 0 reads as "applied". Values seen: 5 on a dev-only instance, 7 on replicated ones; the higher bits are not documented (inferred: replication state) |
| `pk` | rowid of the row in table `t` that this mutation inserted or deleted. UNIQUE over `(t, pk, op)` for `i`/`d` |
| `t` | target app table |
| `o` | 16-byte grouping id, required and fixed-length. Every mutation produced by one processing run shares it: an app instance has one value per request, a mailbox instance a handful across thousands of message mutations. It is neither the replica uuid nor the uuid of the message named in the payload. Undocumented; treat as "which run produced this" |
| `rhash` | msgpack `[2, <28 bytes>]`, i.e. `[Sha224, digest]` of the Mutator that produced the mutation; `scripts/gen-hash.py Mutator.mjs` gives the same value for the matching version. NULL for runtime-internal apps (appmanager) |
| `sha512` | the mutation's content address: `sha512(data)` for roots, `sha512(psha512 \|\| data)` otherwise (enforced by CHECK) |
| `psha512` | concatenated parent hashes, 64 bytes each, slot 0 first then the rest in canonical sorted order; NULL for roots; required for `d` and `u`. For a delete, slot 0 must be the insert it removes. The reference allows at most 1024 parents |
| `data` | msgpack compact SMC: `{0: namespace, 1: name, 3: content}` for inserts, `{6: 1, 3: []}` for deletes (well-known object 1 = DeleteRow), key 6 = 2 with the operation under 3 for updates (UpdateRow). Key 4 sits beside them when the mutation carries `extra` fields |
| `p0`, `np` | generated: first parent hash and parent count |

Example rows, decoded:

```
id=13  l=0 op=i status=5 pk=1 t=person
       {0: 'https://sobamail.com/module/contacts/v1', 1: 'AddPerson', 3: {'uuid': '{<uuid>}'}}
id=15  l=1 op=i status=5 pk=1 t=person_attr_single  np=1 (parent = id 13, via the fk on person)
       {0: '.../contacts/v1', 1: 'SetPersonAttr', 3: {'person': '{<uuid>}', 'key': 'firstName', 'value': 'test'}}
id=4724 l=1 op=d status=7 pk=1 t=attr  np=1 (parent = the SetAttr insert it removes)
       {6: 1, 3: []}
```

Causal edges come from: the fk target's insert, the previous row under the same lww
key (through its delete), and for `d`/`u` the row being changed. That is exactly what
`soba.schema.table` checks declare, so reading a log is the quickest way to verify a
schema does what you meant. One edge never shows: the ordering a `soba.data.find()`
call imposes is recorded outside the parent hashes, so it is in neither `psha512` nor
`sha512`.

## Watching the page over DevTools

Sobamail Desktop (5.x, Chromium 158 through CEF) serves Chromium's DevTools on
`127.0.0.1:50134`. The scripts in `scripts/devtools/` (Node >= 22: `fetch` and
`WebSocket` are built in; no packages) read an app's page, watch its console and its
`/api/v2/object` traffic, and, when allowed, act on it.

The endpoint is off by default. The user turns it on with **Enable CEF Remote
Debugging** under Tools, Options, General, Connection, and lets Sobamail restart; the
port beside the checkbox can be changed (then pass `--port`). A refused connection on
50134 usually means the option is off: ask the user, you can't tick it. While it is on,
any program on the computer can inspect and control every page Sobamail shows, the
mail in the reader pane included, so remind the user to turn it off when the work is
done.

### The scripts

Run them from the project root, exactly as `node
.claude/skills/sobamail-app/scripts/devtools/<script>.mjs …`, one command per call (no
`;`, `&&` or `VAR=` prefix), so the permission rules below match. `--port N` (or
`SOBA_DEVTOOLS_PORT`) picks another port; the host is always 127.0.0.1.

| script | does | tier |
|---|---|---|
| `pages.mjs` | the Sobamail version, and the open pages by instance id and mailbox replica | read |
| `shot.mjs <instid> [out.png] [--selector css] [--scale 1-4]` | a PNG of the page or of one element, zoomed; read it back to look | read |
| `query.mjs <instid> <css> [--limit N]` | per element: tag, text, rect `[x, y, w, h]`, class, role, aria-label, disabled, cursor | read |
| `console.mjs <instid> [--seconds N]` | console messages, uncaught exceptions, browser log entries (failed loads, fonts, CSP) | read |
| `network.mjs <instid> [--seconds N] [--api] [--full]` | every request with status and size; `/api/v2/object` requests and replies decoded from msgpack to their SMC object | read |
| `eval.mjs <instid> '<expression>'` | a JS expression's value, promises awaited | acts |
| `input.mjs <instid> '<steps>'` | real mouse, wheel and keyboard input: click, drag, down/move/up, wheel, type, key, wait, shot | acts |
| `reload.mjs <instid>` | reload bypassing the cache, wait for load, list the scripts loaded | acts |

The read tier can't change anything: the scripts run fixed code in the page (a
selector goes in as a JSON string, never as code), talk to 127.0.0.1 only, and write
nothing but a `.png`. The acting tier can: `eval` runs as the app and can call the
object API, `input` clicks what a user could (create, move, delete, send), `reload`
throws away whatever the user had open.

### Grants

In the project's `.claude/settings.json`, let the read tier run unasked and make the
acting tier ask every time (under `dontAsk` mode an `ask` rule means denied: the user
runs or grants those case by case):

```json
"allow": [
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/pages.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/shot.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/query.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/console.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/network.mjs *)"
],
"ask": [
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/eval.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/input.mjs *)",
  "Bash(node .claude/skills/sobamail-app/scripts/devtools/reload.mjs *)"
]
```

Before acting on a page, say what the action will do to the user's data; drive tests
with throwaway records that mail no one, and delete them afterwards.

### Recipes

- **See a UI change.** `pnpm run dev-watch` rebuilds `assets/`; `reload.mjs` (asks)
  loads the new build and lists its script, so a stale page shows; then `shot.mjs`.
- **Watch what a click sends.** Start `network.mjs <instid> --api --seconds 20` in the
  background, act (the user, or `input.mjs`), read its output: each request's SMC
  object and the reply's (an error under key 2). Same for `console.mjs`, which only
  sees what happens after it attached.
- **Find where to click.** `query.mjs` gives rects in viewport CSS px, the coordinates
  `input.mjs` takes (the device scale factor is 1 here).
- **Drag.** One `input.mjs` call per press and release (`drag`, or `down`/`move`…/`up`
  with a `shot` in between to see the preview). Between calls the user's real mouse
  can move over the window, and the page gets those moves, button up, mid-drag.
- **Check a glyph or an alignment.** `shot.mjs <instid> x.png --selector '<css>'
  --scale 3`.
- **Confirm on the backend.** After an action, `mutlog.py <profile> --instance <instid>
  --tail` shows the mutations it wrote.

### Observed

- `Input.dispatchMouseEvent` reaches the page as pointer, mouse and click events, like
  a hand; `Input.insertText` fires `input` events, so Svelte's `bind:value` updates.
- Several DevTools clients can attach to one page at once (`network.mjs` kept
  receiving while `reload.mjs` reloaded).
- `soba://` requests show in the Network domain like any other: the page, CSS, JS,
  icons, fonts, and the object API as `Fetch` POSTs whose bodies are readable
  (`postDataEntries`, `Network.getResponseBody`).
