# Wire format (SMC) and the Svelte UI

## Structured Message Content

Pretty form (JSON, what you write in a UI and what `soba.task.respond` sends):

```json
{"namespace": "https://sobamail.com/module/contacts/v1", "name": "GetPerson", "content": {"uuid": "{...}"}}
```

Compact form (msgpack, what goes over `/api/v2/object` and into the mutation log):
string keys replaced by integers.

| int | string | meaning |
|---|---|---|
| 0 | namespace | module namespace URI |
| 1 | name | class name |
| 2 | error | set on failures |
| 3 | content | the object's fields |
| 4 | contentAux | auxiliary payload: the `extra` fields of a `soba.data.update` |
| 6 | wellKnownObject | runtime-emitted only: 1 = `{base/v1}DeleteRow`, 2 = `{base/v1}UpdateRow` |
| 65 | contentBytes | a whole document as opaque bytes: an Envelope's signed payload |
| 66 | signature | Envelope: signature |
| 67 | sender | Envelope: signer address |

Keys 0 to 3 are all an app deals with. The rest of the range (5, 7 to 16, 64) belongs
to the Replication SMC, the document replicas exchange
(https://sobamail.com/docs/ref/smc/): apps never build one and never receive one as an
event. Only the Structured Message, the email form, is a public contract; the UI route
and the mutation log are inside the platform and may change between versions.

A DeleteRow mutation on the wire is just `{6: 1, 3: []}`. Object key =
`{namespace}name`. Inside an email, the `Message-Structure` or
`X-Message-Structure` header names the content-id of the attachment holding the SMC
(JSON or msgpack; the runtime does not read the XML form yet). Signed or encrypted
objects are wrapped in a
`{base/v1}Envelope` whose `content` is the real object; the runtime verifies the
signature against From before the app runs, so `envelope.sender` is trustworthy only
when `envelope.signature` is non-empty.

A boolean arrives as the integer 1 or 0 in every document the runtime emits
(SKILL.md): compare with 1.

A failure is an SMC document too: key 2 (`error`) holds a code such as
`Client.Validation` or `Server.InternalError`, and the content is a base-module
`StructuredError` as a positional list, `[namespace, name, code, [arguments]]`, the
arguments being the text for a human.

## The one endpoint

```
POST /api/v2/object
Content-Type: application/msgpack       (application/json also works)
body: msgpack(SMC)
```

Response: msgpack SMC in compact form, produced by whatever the backend passed to
`soba.task.respond`. Check `response.ok`; an empty body (`byteLength == 0`) means
nothing was responded. Content is under key `3`. The reply is msgpack with integer
keys whatever the request's encoding and whatever the status.

The `Content-Type` is compared whole: `application/msgpack` (also `x-msgpack`,
`x.msgpack`, `vnd.msgpack`) or `application/json`, and a parameter after it
(`; charset=utf-8`) makes it a type the route does not take. The body may also be a
whole Structured Message, which the Mutator receives as it would the same message
arriving as mail.

| status | when | body |
|---|---|---|
| `200` | the backend processed the object | what it passed to `soba.task.respond`, or nothing |
| `400` | wrong `Content-Type`, an empty body or one that is no SMC document, or a key the app does not list | none |
| `400` | the backend refused the request as invalid | its own document, or a `StructuredError` of `Client.Validation` |
| `403` | the request comes from another instance's page, or from a frame that is no app page | none |
| `405` | any method but `POST` | none |
| `413` | a reply over 2 GiB | none |
| `500` | `process()` threw, or the app could not be started | the backend's document or a `StructuredError` of `Server.InternalError`; none when the app did not start |
| `503` | the client is shutting down | none |
| `504` | the backend did not start, or did not finish, within 30 seconds | none |

`/api/v1` takes the same requests as msgpack alone.

## Blobs: `GET /api/v2/blob/<blob id>`

```
GET /api/v2/blob/<blob id>?pt=26&pi=<instance id>
```

answers one stored chunk of a blob: `200`, its media type and its size. `pt` is the
type of the blob's parent (26 is the data of an app instance) and `pi` the parent's
id. A blob is stored in chunks, each a `Blob` object with a `blobId` of its own, as
`soba.blob.create()` returns them: ask for each in order. Data shorter than 512 bytes
is never stored as a blob (`create()` hands it back inline), so there is nothing to
fetch. `400` for a bad id or parent, `404` for a blob the mailbox does not hold under
that parent.

## Following changes: `GET /api/v2/event`

A page learns of its instance's mutations from a server-sent events stream and rereads
what changed through its own requests. It needs Sobamail 5.4.0.17052 or later: older builds announce no mutation of a JS app
(`main-debug.log`: `Error 0x1005 deserializing mut=N` per mutation) or crash on its
DeleteRow.

```ts
const events = new EventSource("/api/v2/event");
events.addEventListener("{https://sobamail.com/module/forms/v1}SetProjectState", (ev) => {
    // ev.lastEventId: the mutation id
    const {db, replica} = JSON.parse(ev.data);
    if (replica !== ownReplica) { // soba.app.replicaUuid(), asked of the backend
        rereadProjects();
    }
});
```

- The response is `200`, `text/event-stream`, `Cache-Control: no-cache`, and never ends.
  It opens with `: ok` and `retry: 2000`, then one event per mutation written to the
  instance, whoever wrote it (this page, another page, replication), in id order:

  ```
  event: {https://sobamail.com/module/forms/v1}AddSchemaNode
  id: 14
  data: {"db":"main","replica":"{b55b95e9-08fc-4df5-95b6-6a1e6eda2bfa}"}
  ```

  `event` is the mutation's object key, `id` its mutation id (`<db>:<id>` for a db other
  than `main`), `data` a one-line JSON object: `db`, the db it went to, and `replica`, the
  braced uuid of the replica that wrote it. No content, no table, no row: reread through
  your GetAll.
- `replica` is what `soba.app.replicaUuid()` [NR] answers on the replica that wrote the
  mutation, whichever of its pages made the request; a peer's mutation carries the peer's.
  A page gets its own from a request of its backend (formbuilder: `UserInfoGet`'s
  `replica`). A store with no replica uuid answers the nil uuid, unbraced
  (`00000000-0000-0000-0000-000000000000`), which matches no event.
- `EventSource` dispatches each event under its key, so a listener per key you follow;
  `onmessage` never fires. A batch (one request's mutations) comes as consecutive events
  in one chunk, delivered to the listeners in the same millisecond, a few ms after the
  request's own response.
- A deletion is announced as `{https://sobamail.com/module/base/v1}DeleteRow` whatever
  table it left; the event does not say which. An lww replacement writes a DeleteRow and
  then the new insert, whose key names the table; a DeleteRow that comes alone is a
  `soba.data.delete()`. Map DeleteRow to what your backend deletes. A
  `soba.data.update()` is announced the same way as
  `{https://sobamail.com/module/base/v1}UpdateRow`, whichever table holds the row: a
  page that shows a column the backend updates listens for it (the counter tutorial
  does).
- Besides presence (below) and the answers to the page's cross requests (next section),
  only mutations ride it: a request that writes nothing leaves no event. An insert event
  is announced under the namespace its class declares, which need not be the app's main
  one (formbuilder's `form` table: `{https://sobamail.com/module/forms/fill/v1}AddForm`).
- The browser reconnects by itself and sends `Last-Event-ID`; the stream then opens with
  every applied mutation since that id, in order, before anything new.
  `Last-Event-ID: 0` replays the whole log. A malformed id answers `400`, an id naming a
  db the instance lacks opens an empty stream, `POST` answers `405`, and a page gets its
  own instance's stream only (another instance's URL: `403`). Delivery is at least once:
  an event means "reread", never count them. A non-200 answer to a reconnect (the `400`)
  makes the browser close the `EventSource` for good (`readyState` CLOSED, no
  retry): reopen it yourself from `onerror` and reread once it's open, since a new
  stream does not replay what was missed.
- There is no v1 route and no query parameter. It's SSE because CEF can't serve
  WebSockets on `soba:`. The counter tutorial in the developer docs has the minimal
  client.
- `main-debug.log` logs each open as `Event stream open for <account>, N streams`.

The pattern the reference apps share (formbuilder's `MutationFollower` in
`ui/src/api/sync.ts`, Calendar's `listen()`/`markStale()` in
`ui/src/lib/store.svelte.ts`, Contacts' `watch_people` in `ui/src/lib/model.ts`):

- A map from the keys the page follows to what each one rereads; a key a page cannot
  attribute (DeleteRow, the stream's `open`) rereads everything. The events that
  arrive together reread each list once (a `setTimeout(0)` after the first, or a 50 to
  150 ms timer), and a list is never reread twice at once, so an older answer cannot
  land after a newer one. A paged list rereads the loaded pages in one request (limit
  = offset + pageSize), which keeps the scroll position.
- Open the stream *before* the start-up reads and hold the rereads until they are done:
  a write that lands while they run is announced and reread after them. Close it in
  `onDestroy`; reopen a CLOSED one yourself. Mock mode (no runtime) opens none.
- An event its own replica wrote rereads nothing when the page shows what its requests
  wrote without a reread (a Put that updates the page in place). Keys a mail handler
  writes too are reread whoever wrote them: the mail may be processed on this replica.
  Until the page knows its replica, and for data naming none, every event rereads;
  compare uuids unbraced and lowercase. The cost: a second page of the instance on the
  same replica sees the first one's writes only at its next reread.
- jsdom has no `EventSource`: tests stub one as an `EventTarget`
  (`vi.stubGlobal("EventSource", ...)`; formbuilder's
  `ui/src/api/__mocks__/eventsource.ts`, Calendar's `App.test.ts`, Contacts'
  `ui/src/lib/watch.test.ts`) and play the runtime with
  `emit(objkey, mutid, replica?, db?)`, another replica's by default.
- To see the raw stream without writing anything, run in the page (devtools `eval.mjs`)
  `fetch("/api/v2/event", {headers: {"Last-Event-ID": "0"}, signal})` and read its body
  for a second or two, then abort: it replays the log.

Presence rides the same stream. An app that lists
`"{https://sobamail.com/module/base/v1}PresenceStatus"` in `objects` (by its key: base
has no class for it) gets one event per colleague of the account, `data` the object as
JSON with `content: {address, state}` (2 online, 1 offline, 0 unknown). These events
carry no `id`. A stream that opens or reopens starts with the statuses known then, and
the last event for an address is its current status. Contacts does this.

## Cross requests: asking the other apps of the mailbox

A page can send an object that its own backend does not list to the apps of the same
mailbox that do. The reference is https://sobamail.com/docs/ref/cross-requests/, the
guide https://sobamail.com/docs/cross-app-requests/; Calendar's `ui/src/lib/cross.ts`
(copied from soba-chat) is a working client. Three base-namespace objects carry it. The
client handles them itself: they reach no backend, and no app lists them.

1. Open the event stream first.
2. `POST /api/v2/object` a `GrantRequest`, `content: {objectKey}`. `200` the grant is
   on record or the user allowed it now, `401` denied (or the view went away), `404`
   no other instance in the mailbox lists the key, `400` a bad key. Without a grant
   on record the request stays open while a banner asks the user: Allow (this
   instance), Always Allow (every instance of the app), Deny (nothing recorded, the
   next request asks again). A grant covers one object key, replicates to every
   device, and is removed on the Application Manager's Grants screen.
3. `POST` a `CrossRequest`, `content: {id, object}`: `id` is 1 to 128 bytes of the
   page's choosing, `object` a whole SMC document. `202` it is on its way, `401` no
   grant, `400` a bad `id` or `object`, `429` five requests of the instance wait
   already. No reply has a body.
4. Every instance of every app that lists the key, the asking one aside, gets the
   object in `process()` exactly as if its own page had posted it, and answers with
   `soba.task.respond()`. It can't tell the two callers apart. Going by the reference
   it is handed the object alone, not the `id`, so anything the answering app must
   see (an idempotency key, for one) travels inside the object.
5. Each answer is a `{base/v1}CrossResponse` event on the asking instance's stream,
   `data` the object as JSON: `content: {id, appId, instanceId, object}`, where
   `object` is the answer (the backend's refusal or a `StructuredError` for a request
   it failed). An instance that responds nothing leaves no event. A last event,
   `content: {id, eos: true}`, says that every handler ran, not that any answered.

What the page has to cope with:

- The client handles one instance's requests one at a time, in the order it accepted
  them; five more may wait. One posted while five wait gets the `429` and is dropped:
  no event follows, the page sends it again later. Debounce requests that follow
  typing.
- The events have no `id`, so a reconnect replays none of them: an answer pushed while
  the page's stream is down is lost. Give every request a timeout of its own.
- Every open stream of the instance gets every answer: ignore the ids you did not
  send. Answers come one per instance, in no promised order, and an answer of an
  unexpected `name` is another app's reading of the same object.
- JSON carries the answer, so binary values arrive as base64 strings and integer map
  keys as decimal strings.
- Ask for the grant when the user reaches for the feature, not at load, and not again
  on your own after a denial. Hide the feature on a `404`.

On the answering side there is nothing to opt into: an app answers cross requests for
the objects it lists. So a listed object is reachable by any app the user allows, with
any content, as often as that app likes: validate it as you would anything from
outside. Keep reading and writing in separate objects (a grant names one key, and the
banner shows it), and let a handler write only for an object whose name says so.

## Launch fragments

The client opens an app's page at `soba://<instid>.<replica>.instance/#<fragment>`, and
the fragment says what to show (https://sobamail.com/docs/ref/launch-fragments/).

- Read `location.hash` on load and on every `hashchange`, act on it, then drop it
  with `history.replaceState` so that a reload does not apply it again. Drop one you
  don't understand the same way. An instance is open in one place at a time: a launch
  on a fragment while it has a tab switches to the tab and changes the fragment.
- The fragment is a path, optionally `?` and a query, encoded by Qt: a space is `%20`
  and a `+` stays a literal `+`. Decode each item with `decodeURIComponent`, never
  with `URLSearchParams`, which would turn the `+` of `user+tag@example.com` into a
  space. A uuid rides braced, as `%7B...%7D`.
- `pane/<pane>[,<pane>]` is sent to every app: the main window's side bar shows the
  app's `left` pane in a narrow view. Show the named panes alone, and keep this one
  in the URL. From there, `window.open("#<fragment>", "_blank")` opens the whole app
  in its tab; the client refuses a new window on any other URL.
- A notification's `link` is `/#<fragment>` in the same grammar (soba.signal in
  runtime-api.md).
- The client answers one fragment itself: a link to `#mail/<message uuid>` with
  `target="_blank"` shows that mail of the instance's mailbox. An app can't read the
  mailbox, so this is how it shows a message.

Calendar's `ui/src/lib/fragment.ts` and Contacts' are small parsers to copy.

## ui/src/lib/Response.ts

Shared between the published apps. It exports `KeyMsgpack` (the integer enum above),
`KeyJson` (the string names), `SmcCompact` and `SmcPretty` types, and
`ResponseCompact`, a class that decodes an ArrayBuffer with `@msgpack/msgpack` and
exposes `namespace`, `name`, `content`, `contentAux` and the rest as getters. Copy it
into a new UI rather than rewriting it. The copies differ: take one that has an
`error` getter and doesn't `console.log` every response (responses carry user data).

## Component pattern (Svelte 5)

```svelte
<script lang="ts">
    import { onMount } from "svelte";
    import { encode } from "@msgpack/msgpack";
    import { ResponseCompact } from "../lib/Response";

    let inboundLimit: number | null = $state(null);

    type LimitsGetResponseType = { inbound: number | null; outbound: number | null };

    async function fetchLimits() {
        let buffer;
        try {
            const response = await fetch("/api/v2/object", {
                method: "POST",
                headers: { "Content-Type": "application/msgpack" },
                body: encode({
                    namespace: "https://sobamail.com/module/mailboxmanager/v1",
                    name: "LimitsGet",
                    content: [],
                }) as BodyInit,
            });
            buffer = await response.arrayBuffer();
        } catch (error) {
            console.error("Failed to fetch limits:", error);
        }
        if (buffer) {
            const object = new ResponseCompact(buffer);
            if (object.content) {
                inboundLimit = (object.content as LimitsGetResponseType).inbound;
            }
        }
    }

    export async function saveLimits() { /* same shape with name: "LimitsPut" */ }

    onMount(fetchLimits);
</script>

<div class="card-content">
    <h2>Per-message Limits</h2>
    ...
</div>
```

Conventions seen across the apps:

- One `.svelte` card per backend concern, each exporting its `save*()` so
  `App.svelte` can call them from one Save button.
- `$state` for fields, `onMount` for the initial fetch, errors to `console.error`.
- Shared styles in `src/design/*.css`, shared `app.css`, `main.ts` mounting
  `App.svelte`. These files are identical across the apps.
- `@msgpack/msgpack` is the only runtime dependency.

## Build setup

`ui/` is its own pnpm project (no root workspace). `package.json` scripts:

```
dev        vite                                   (not usable: the app must be served by Sobamail)
dev-watch  vite build --watch --config ./vite.config.devel.ts
build      vite build
check      svelte-check --tsconfig ./tsconfig.json
```

`vite.config.devel.ts`:

```ts
export default defineConfig({
    plugins: [svelte()],
    build: { minify: false, outDir: "../assets", emptyOutDir: true },
});
```

`assets/` is the live directory the runtime serves and is gitignored: a developer-mode
instance is served from it as it is on disk at each request, a deployed one from the
assets frozen with its version. Debug the page over DevTools (debugging.md), by hand
through Chrome's `chrome://inspect` (Devices, Configure, add `localhost:50134`) or the
Inspect button in Sobamail's About dialog; all need **Enable CEF Remote Debugging**.
Larger UIs (the app store) add `vitest`
(`pnpm run test`, `src/**/*.test.ts`) and a `check` script that also runs a
`tsconfig.node.json` pass; prefer `pnpm run check` over raw tsc. A pattern worth
copying: run the module's request objects in vitest on a stand-in `soba` runtime over
sql.js, and render `App.svelte` against it with `fetch` stubbed.

What Sobamail Desktop lets an app page do: a user-clicked `mailto:` link opens
Sobamail's composer (older versions hand it to the OS mail client); a file download
is cancelled for now (no `blob:` requests, no download handler); `<input type="file">`
works.
