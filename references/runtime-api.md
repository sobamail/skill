# The soba runtime API

Condensed from the Sobamail developer reference (https://sobamail.com/docs/ref/runtime/,
which wins where the two disagree) and the base module source
(model/Base.mjs in https://github.com/sobamail/base). Functions marked **[NR]** are non-deterministic and
throw when called while a replicated mutation is being processed or replayed.
Determine the context with `soba.app.isReplicated()`.

Contents: imports and the base module; special values; soba.app; soba.data;
soba.schema; soba.db; soba.task; soba.signal; soba.mail; soba.log; soba.pack / text / binary;
soba.blob; soba.clock; soba.platform; soba.type.

## Imports and the base module

```js
import "soba://computer/R2";                                   // must be the first import
import {DeleteRow, Message, NotFoundError}
    from "https://sobamail.com/module/base/v1?sha224=<BASE_HASH>";
```

Every import carries a `?sha224=` pin (Hashes in dev-and-deploy.md). Deployed
modules form one shared, content-addressed codebase. The base module is built into
the runtime: take `<BASE_HASH>` from the skeleton the Application Manager generated,
or from the "must be:" line the runtime logs for a stale one, never by hashing the
copy in https://github.com/sobamail/base, which can lag the runtime's.

How a module resolves:

- Every imported module declares `export const namespace`, a string equal to the URL
  that imports it minus the `?sha224=` query. A missing one, one that is no string, or
  one that differs refuses the module (error 529). The root module declares none: its
  namespace is `https://<appid>`.
- Only the Mutator imports the computer, as its first import. A module it imports
  needs none of its own (Contacts' and Calendar's have none); one that names a computer
  the platform lacks refuses the app.
- A deployed module resolves by its hash alone,
  `apps/code/<b32hex[0:2]>/<b32hex[2:]>.mjs`. A refused import (no module under the
  hash: 516, contents that do not match it: 537, a malformed hash: 531, a root module
  that does not match the instance's root hash: 538) ends the initialization with
  `PR_ErrInitContext` (4) and nothing of the app runs; the log carries the code.
- A developer-mode instance (one with no root hash) takes the modules under its
  develroot, `apps/devel/<appid>/<host><path>.mjs`, under any hash or none. Every other
  import, the base module's included, is checked as in a deployed app.

Base module exports (`https://sobamail.com/module/base/v1`), from Base.mjs:

| export | use |
|---|---|
| `DeleteRow` | KEY only; the mandatory `deleteEvent`; well-known object 1 |
| `UpdateRow` | `{column, op, value}`; well-known object 2 |
| `Message` | email object. `static extractObject(message, meta)` returns the SMC object `{namespace, name, content}` or null (limbo, unstructured, malformed). Instances: `uuid`, `headers` (array of `[name, value]`), `from`/`to`/`cc`/`bcc` (arrays of `EmailAddress`), `sender`, `subject`, `messageId`, `dateMsec`, `bodyText`, `bodyHtml`, `bodyObject`, `attachments`, plus `hasHeader`, `getHeader*`/`setHeader*`/`addHeader*` families, `addTo/addCc/addBcc`, `genUuid()`, `genMessageId()` (sets `Message-Id` from `soba.type.messageId.gen()` and the From domain; set `from` first), `verify()` (calls `soba.mail.verify` on the instance), `validate()` |
| `Notification` | `{id, title, body, topic, link, thread, badge}`, what `soba.signal.emit` hands the client (see soba.signal) |
| `EmailAddress` | `{name, address}` |
| `MessageBodyText`, `MessageBodyHtml`, `MessageBodyData` | body parts; string content is UTF-8 encoded for you |
| `MessageAttachment` | `{name, type, blobs, contentId}`; the bytes go in `blobs`, and a string is NOT encoded for you (see soba.mail) |
| `Blob`, `BlobTransform*` | blob descriptors (id, sizes, digests, transforms); `Blob.MAX_SIZE` is 1 GiB; digest ids Sha1=1, Sha224=2, Sha256=3, Sha512=4, Sha384=5 |
| `NamedDigest` | `{algo, value}` |
| `NotFoundError`, `BlobDataReadError` | thrown by `soba.data.find` and blob reads |
| `namespace` | the base namespace string |

Note the incoming `message.from` shape in the responder tutorial is array-of-pairs
(`message.from[0][0]` name, `[0][1]` address) while outgoing uses `{name, address}`
objects; Base.mjs setters accept both.

## Special values

`ArrayBuffer (Tagged)`: returned by `soba.data.*` as a mutation handle: the mutation's
hash, 64 bytes of SHA-512, passing `instanceof ArrayBuffer`. Pass it back
to `delete`/`update` as `parent`. Any ArrayBuffer is accepted there, but a tagged one
is what establishes the causal link. The `soba.binary` functions take a `Uint8Array`,
so view a handle before encoding or comparing it
(`soba.binary.b64Encode(new Uint8Array(hash))`, 88 characters); the buffer itself
fails with "Arg 1 must be a Uint8Array".

## soba.app

| call | returns | notes |
|---|---|---|
| `soba.app.account()` [NR] | `String` | this mailbox's email address |
| `soba.app.instanceId()` | `String` | base32hex uuid of the instance |
| `soba.app.isReplicated()` | `Boolean` | true while running a replicated object |
| `soba.app.objectKey()` | `String` | the key of the object being processed |
| `soba.app.replicaUuid()` [NR] | `String` | braced uuid of this replica, as the event stream's `replica` names it; the nil uuid, unbraced, on a store without one (wire-and-ui.md) |
| `soba.app.users()` [NR] | `String[]` | addresses sharing this instance |

## soba.data

Deterministic data layer; the only writes allowed in replicated handlers.

- `soba.data.insert(table, data)` where `data` maps column to
  `String|Number|BigInt|ArrayBuffer|null` (an instance with matching fields works; a
  `BigInt` must fit a signed 64-bit integer). A `Boolean` is recorded as the `Number`
  1 or 0; write the 1/0 yourself (SKILL.md). Returns `{hash}`; `inserted`/`applied`
  are reserved, do not rely on them. An insert identical to one already in the log
  generates no new
  mutation, and `hash` is the existing one's. Passing an instance of the insert event
  is the common shortcut (`soba.data.insert("person", this)`). A column whose `fk`
  targets a table's `id` takes the parent row's mutation handle. A table whose insert
  class declares `static MUST_BE_SIGNED = true` takes the content of a signed
  `Envelope` and nothing else (Shared instances in app-anatomy.md).
- `soba.data.find(table, object)`: `object` names a complete lww key of the table (the
  column of a single-column lww, or every column of a multi-column one, in any order);
  a partial key is refused ("Query does not contain unique columns"). Further keys may
  name other columns: a row matches when
  every named column holds the given value. Returns
  `{object, hash: ArrayBuffer (Tagged), deleted: Boolean, signer}`. `object` is the
  matching insert as the string-keyed SMC it was recorded as, `{namespace, name,
  content}`, with the row under `content`. `signer` is the address that signed the
  `Envelope` the row arrived in, `null` for a row that arrived in none. Deterministic,
  allowed when replicated. The call itself orders the mutation in progress after the
  one it found: every replica holds the new one back until the found one is applied.
  That edge is recorded outside the parent hashes, so it leaves the new mutation's
  hash unchanged. When no matching insert ever existed the call throws a fatal
  exception: the run ends as one that threw even when the app catches it, and every
  later `soba.data.*` call in the same pass fails ("Execution was aborted
  previously"). Check with `soba.db.exec` first where you can.
- `soba.data.findLast(table, object)` [NR]: the newest matching row, same return
  shape. `object` may name any columns; no lww key is needed.
- `soba.data.exists(table, object)`: the read for replicated context, where
  `soba.db.exec` throws. `object` may name any columns. Returns `{found: true,
  deleted}`. A query that names a complete lww key also finds a deleted row and flags
  it; one that does not matches live rows only. When no matching insert ever existed
  (without an lww key: when none is live) it throws the same fatal exception as
  `find`, so a miss refuses the object at hand. It states a precondition, such as
  "this sender holds the Admin role".
- `soba.data.missing(table, object)`: the opposite. It throws the fatal exception while
  a matching row is live, so a hit refuses the object; otherwise it returns `{found,
  deleted}`, where a `found` row is a deleted one. A key that names no column throws
  an ordinary exception the app may catch. `soba.data.missing(table, hash)` answers
  for the row one insert mutation wrote, whatever became of its lww key since.
- `soba.data.delete(table, hash)`: emits a `DeleteRow` mutation that depends on the
  insert named by `hash`. The rows of other tables whose `fk` names the deleted row go
  with it by cascade, with no mutation of their own. A hash that names no row of the
  table throws; deleting a row that is deleted already is a no-op, with no mutation.
- `soba.data.update(table, {parent, column, op, value}, extra)`: a relative update of
  one column of the row `parent` names. The runtime assumes the operation commutes and
  does not check it: `"+"` and `"*"` converge, while a subtraction or a division is
  applied all the same and leaves replicas that saw the updates in different orders
  with different values. An update whose row a `DeleteRow` deleted, before it or
  concurrently with it, is ignored: the row ends deleted on every replica. `extra`
  fields are merged into the mutation (under key 4, `contentAux`) but not written to
  the table. Use `extra: {uuid: soba.type.uuid.v4()}` from a non-replicated handler to
  defeat deduplication of identical updates.

## soba.schema

`soba.schema.table(defn)`: callable only from the Mutator constructor. A table is
declared once: a second declaration of a `name` is refused, whatever it holds.

```
defn = {
  name: String,
  insertEvent: Class,          // the table is identified by this object's KEY
  deleteEvent: DeleteRow,      // required, always the base module's DeleteRow
  columns: [{name, checks: [{op, value?, table?, column?}]}],
  checks:  [{op: "lww", columns: [..], value: true} | {op: "fk", table, columns: {local: remote}}],
}
```

The check operators, the lww semantics and the generated table shape are under
Declaring tables in app-anatomy.md.

## soba.db

`soba.db.exec(query, ...params)` [NR]: read-only SQLite, on the instance's own database
alone (an `ATTACH` fails). Parameters bind by position: `?`, and the named forms `:a`,
`@a` and `$a` as well; `?NNN` binds by number. One not supplied binds NULL.
Params: `null|true|false|Number|BigInt|String|ArrayBuffer` (booleans are fine here:
nothing is persisted). A whole `Number` from -2^53+1 to 2^53-1 binds as INTEGER, any
other `Number` (2^53 included) as REAL; a `BigInt` binds as INTEGER within -2^63..2^63-1
and throws outside it, so pass a `BigInt` for a larger integer. Returns
`{code: Number, data: any[][] | null, text: String}`, `code` 0 on success, `data` null
on failure. An INTEGER reads back as a `Number` within -2^53+1..2^53-1 and as a `BigInt`
beyond. Table names are the declared ones; runtime tables start with `_soba_`. Declared
columns have `text` affinity, so a stored number reads back as a string: a flag stored
as 0 comes back `"0"`, which is truthy. The SQLite (3.53.3) has the JSON functions built in
(`json_each`, `json_group_array`). `exec` runs in a read-only transaction of its own
and sees the database as it was committed before the event began: a row the same pass
inserted or updated is not visible to it, and one that `soba.data.delete` removed
still is. To read back what a pass wrote, query it from a later request.

## soba.task

`soba.task.respond(object)`: the ephemeral response to the current event, what the UI
receives for its request. Callable in either context: a request processed as a
replicated mutation gets its answer the same way as a non-replicated one. A second
call in the same event replaces the first response.

`object` must be an instance of a class with a static KEY (one of the app's own
classes, or the base module's `Message`); it goes out as SMC with that namespace and
name, so the UI can switch on `name`. A plain `Object`, or any other value, throws.
Its fields must be msgpack-serializable (see soba.pack), so a boolean goes out as 1/0
and the UI reads a `Number` (SKILL.md).

`soba.task.emit` is internal to the runtime and not part of the app API: don't call it.

## soba.signal

`soba.signal.emit(object)`, either context: hands a keyed object (as for `respond`) to
the mail client, which acts on the ones it knows and ignores the rest. It knows the
base module's `Notification`:

- `id`: non-negative integer; a later one with the same id from the same instance
  replaces it.
- `title`, `body`: non-empty strings. `topic`: the notification topic's name.
- `link`: `null` or a location in the app's own page: `/` then `#`, `?` or a path
  segment character, never `//`. Anything else makes `validate()` throw and the
  client drop it. A click opens the app only on a `/#<fragment>` link (the fragment
  as written); with no link, or a path/query link, the click just removes the card.
- `thread`: `null` or a key of the app's own; same-thread notifications stack into
  one card.
- `badge`: the number on the app's icon, `null` to leave it; `0` clears it and takes
  the instance's notifications off the bell.

The client lists them as cards under the bell, newest first. A notification is new
(top of the list, plus a desktop notification, at most one per 8 s for apps and mail
together) when its badge is above the instance's badge, or, without a badge, when its
id is not listed or the listed one differs in `title`, `body`, `topic`, `thread` or
`link`. Otherwise it replaces its id in place, silently: so after a read, resend the
latest unread item with the lower badge.

A notification whose `/#` link is the page on screen (same instance, active window,
same fragment path after percent-decoding, no shared query item with a different
value) is taken as seen: no card, no desktop alert, its id's card removed; the badge
still applies. Keep the page's fragment in step with what it shows and link to it.
A link `/#message/<mail uuid>[?query]` is about that mail: the client drops it when
the mail is only in the trash or gone, and removes its cards when the mail is
deleted. Full rules: the developer reference's launch fragments page, "the link of a
notification".

## soba.mail

`soba.mail.send(message: Message)` [NR]. The runtime files the message when the event
completes: an event that throws after it called `send()` sends nothing. Don't use the
value the call evaluates to.

A message with an attachment:

```js
const message = new Message();
message.genUuid();                                  // else the all-zero uuid
message.from = [ {address : soba.app.account()} ];
message.to = addresses.map((address) => ({address}));
message.subject = subject;                          // a non-empty String
message.bodyText = text;                            // a String is encoded for you
message.attachments = [ new MessageAttachment({
    name : "notes.txt",
    type : "text/plain",
    blobs : [ soba.text.encode(notes).buffer ],     // raw ArrayBuffer: NOT encoded for you
}) ];
soba.mail.send(message);
```

`soba.mail.sign(message: Message)` [NR] returns the signed `Message` (the object inside
a `{base/v1}Envelope`); it throws when the account can't sign. Send what it returns.
The signed message gets a new Message-ID, which replaces any the message had, and the
mail goes out with it: read `signed.messageId` (in the header's angle brackets) to
name the mail, never one set before signing. The signature covers the structured
object, not the readable bodies, so `bodyText` and `bodyHtml` can be set on the
signed message before `send()`. soba-chat's `signedMail()` does this to end every
mail with a link that names its Message-ID.

`soba.mail.verify(message: Message)` (also `message.verify()`) returns `true` for a
signed mail whose signature verifies, `false` for one that is not signed (a plain mail,
a Structured Message whose root is not an `Envelope`, an `Envelope` without a
signature), and throws when the signature fails: uncaught, the event processes
nothing. `soba.mail.verifyEnvelope(content)` does the same for an `Envelope` held
apart from its mail (a field of another object); it takes the `Envelope`'s content, a
plain `Object` (there is no Envelope class):

```js
const root = message.bodyObject.content;
if (root.name == "Envelope" && soba.mail.verifyEnvelope(root.content)) { /* signed, valid */ }
```

There is no `addAttachment`: assign the array. Keep blobs raw ArrayBuffers: a string
blob becomes an invalid `Blob`, and `Blob.toMsgpack`'s inline branch calls
`new Uint8Array.from(...)`, which throws. A module that the UI bundles too can't
import the base module, so have the Mutator pass `Message` and `MessageAttachment`
to the object's `process()`.

## soba.log

`soba.log.debug|info|warning|error(message: String)`.

## soba.pack, soba.text, soba.binary

- `soba.pack.msgpack.write(object)` returns a raw ArrayBuffer. It was
  `soba.pack.msgpack(object)`; the old name is gone, same arguments and bytes.
  Encoding is canonical but insertion-order sensitive, so `{a,b}` and `{b,a}` hash
  differently; numeric-string keys of an `Object` sort first (JS property order).
  Takes `null|true|false|String|Number|BigInt|ArrayBuffer|Uint8Array|Array|Object|Map`
  and throws on anything else, nested included. Booleans pack as 1/0. A `Map` packs in
  its own order and may mix `String` keys with integer `Number` keys
  (-2^53+1..2^53-1), which pack as msgpack integers; a `BigInt` key or any other key
  throws.
- `soba.pack.msgpack.read(buffer: ArrayBuffer|Uint8Array)` decodes one document:
  nil → `null`, float → `Number`, string → `String`, bin → raw `ArrayBuffer`, array →
  `Array`; a map with only string keys (or none) → `Object`, a map with an integer key
  → `Map` (keys keep their type). An SMC document (`{0,1,3}`) therefore reads as a
  `Map` (`doc.get(1)` is the name, `doc.get(3)` the content) whose string-keyed
  content is an `Object`. Throws on truncated bytes or a key outside the rule above.
- Numbers, both directions: a whole `Number` in -2^53+1..2^53-1 packs as an integer,
  every other `Number` (2^53, 1e30, 0.5) as a float; a `BigInt` packs as an integer
  within -2^63..2^63-1 and throws outside. `read()` gives an integer in
  -2^53+1..2^53-1 as a `Number`, beyond that (up to 2^63-1) as a `BigInt`, and throws
  above 2^63-1. So a small `BigInt` reads back as a `Number`.
- `soba.text.encode(string)` returns the UTF-8 bytes as a `Uint8Array`: take `.buffer`
  for an ArrayBuffer, as Base.mjs does. `soba.text.decode(buffer: Uint8Array)` goes
  back.
- `soba.binary.equals(a, b)`, `soba.binary.b64Encode(buffer)` (standard base64 with
  padding, not url-safe), `soba.binary.b64Decode(text)` (returns a `Uint8Array`,
  like `soba.text.encode`: take `.buffer` for an ArrayBuffer). They take `Uint8Array`
  arguments and refuse an `ArrayBuffer`, a tagged handle included: pass
  `new Uint8Array(buffer)`. `b64Decode` takes a `String` or a `Uint8Array` of its
  characters, lets the padding be left out, and throws on anything that is not standard
  base64 (the url-safe alphabet included).

## soba.blob

`soba.blob.create(data: ArrayBuffer)` returns an `Array` of the blob's parts. Data
shorter than 512 bytes stays inline: the array's one element is `data` itself. Longer
data is stored in chunks of at most 1 GiB, one base-module `Blob` object per chunk,
whose `blobId` derives from the contents (the same data gives the same ids) and
matches `soba.type.blobId.pattern`. There is no runtime call to read a blob back by id
yet; a page reads a chunk with `GET /api/v2/blob/<blob id>` (wire-and-ui.md).

## soba.clock

- `soba.clock.logical.digest()` [NR] returns the digest of the newest mutation in the
  instance's log on this replica as a tagged ArrayBuffer, or `null` while the log is
  empty (a mutation with `null` as its dependency has no parent). Usable as a
  dependency handle but coarse: the newest mutation may be another event's, which can
  stall convergence on replicas that are behind. Prefer a specific handle from
  `find()`. (`soba.clock.logical.id()` is gone from the API.)
- `soba.clock.physical.secs()|msecs()|usecs()` [NR] each return a `BigInt`. `Math.*`
  and mixed arithmetic with a `Number` throw on it ("Cannot convert a BigInt value to
  a number"); wrap in `Number()` to store it or compare with `Date.now()`. Milliseconds
  fit a `Number` exactly.

## soba.platform

`soba.platform.releaseChannel()` (`"Stable"` in production), `soba.platform.version()`
[NR], a `String` of four dot-separated integers, `"major.minor.patch.build"`: the form
is promised, the values are not. There is no public `isTest()`; don't branch on it.

## soba.type

- `soba.type.{uuid,address,blobId,domainName,userName,folderName,instanceId,namespace}.pattern`:
  regex source strings for `regexp` checks and `new RegExp(...)`.
- `soba.type.{blobId,userName,domainName,folderName}.isValid(s)`: pure validators.
  `isValid` is not implemented for uuid, address and namespace; use `.pattern`.
- `soba.type.uuid.v4()` [NR]: braced uuid string, as a tagged `String` object, not a
  primitive string.
- `soba.type.instanceId.gen()` [NR]: a fresh app instance id, a uuid v4 in base32hex
  without the trailing `=`.
- `soba.type.messageId.gen(fromDomain)` [NR]: a fresh Message-ID, bracket free: a
  lowercase uuid v4 without braces, `@`, `fromDomain`. An empty domain gives
  `missing-sender.error.sobamail.com`, one with an `@` `invalid-sender.error.sobamail.com`.
  Signing replaces it (see soba.mail).
