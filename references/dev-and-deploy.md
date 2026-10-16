# Dev environment, tutorial sequence, deployment

From the Sobamail developer docs (dev environment, counter tutorial, responder
tutorial, deployment) plus the conventions of the reference apps.

## Dev mode

- In Sobamail: Apps folder, Application Manager, "Instantiate In Dev Mode" (the
  Instances screen's **New App** opens the same form), enter the app id
  (`<name>.<user>.user.app.<domain>`) and a name of 3 to 32 characters, Submit. Click
  the instance under Apps to open its UI. A second Submit of the same app id makes no
  second instance: it renames the existing one.
- The Hello page shows the **develroot**, e.g.
  `apps/devel/<appid>` under the profile folder. It contains `GITINIT.md`,
  `Mutator.mjs`, `README.md`, `assets/index.html`. `Mutator.mjs` and
  `assets/index.html` are hardcoded entry points.
- Dev mode: a single local instance, no replication; the app's own modules resolve
  from the develroot by namespace-derived path, with relaxed pins (see Hashes).
- After editing `static objects`: Application Manager, Instances, select the
  instance (devmode icon), "Reload Objects".

## Starting a new app (the tutorial sequence)

1. Instantiate in dev mode (above). The Application Manager writes the skeleton
   `Mutator.mjs` and `assets/index.html` into the develroot; start from those and
   never write a skeleton yourself.
2. `git init -b main`, commit `Mutator.mjs` before editing (the skeleton's header
   says so).
3. UI: `pnpm create vite ui --template svelte-ts`, `rm -rf assets`,
   `echo /assets > .gitignore`, add `ui/vite.config.devel.ts` and the `dev-watch`
   script (see wire-and-ui.md), `pnpm i`, `pnpm add @msgpack/msgpack`,
   `pnpm run dev-watch`. Reload the app in Sobamail after each build. `assets/` is
   build output: leave it out of reviews and diffs.
4. Then the recipe in SKILL.md: the model module with its `namespace` and event
   classes, the tables, the two maps, `process()`; for a mail-driven app
   `[Message.KEY, false]` and a reply sent from the non-replicated handler.

## Hashes

Every `?sha224=` pin is the SHA-224 of the imported module file, as url-safe base64
without padding or as base32hex. Keeping pins current is the app developer's job;
the runtime never rewrites an import.

- When you change a module, run `scripts/gen-hash.py <file>` and put the value into
  every import of it, in the encoding that import already uses. A pin is part of
  the importer's content, so the importer's own hash changes too: work from the
  leaf modules up to `Mutator.mjs`.
- In developer mode a missing or stale pin on a module of the develroot only logs a
  warning, one per import. The URL after "must be:" is the other way to get the value.
  Never guess a hash. The base module's pin is not one of these: the generated
  skeleton carries the current one, and a wrong one is refused in developer mode too
  (runtime-api.md, Imports).

  ```
  W| Module 'https://sobamail.com/module/calendar/v1' import URL must be: https://sobamail.com/module/calendar/v1?sha224=<hash>
  ```

- Deploying with a stale pin fails, with the same message.
- In review, pin churn is expected noise, but a module change without the matching
  pin updates is a defect.

## Deployment ("freezing")

1. Stop `dev-watch`; in `ui/` run `pnpm run build` (release build into `assets/`).
2. Application Manager, Instances, select the dev-mode instance, Deploy. The runtime
   builds an `{https://sobamail.com/module/appmanager/v1}AppInfo` object with the
   digests of every component (root module, imports, assets, icon) and stores it in
   the Application Manager's `appinfo` table; modules are copied into the shared
   `apps/code/` store, assets into `apps/assets/<digest>/`.
3. The toast reads `App Deployment OK! id=N` and the app appears on the **Packages**
   screen at that version. Select it there and click **Instantiate**, **Private** to
   get a data store: an instance in the Apps folder with a fresh instance id.
   Unlimited instances.

Deploy fails when: an import pin is stale (see Hashes), the `version` is lower than a
deployed version of the app id (an equal one answers `App was already deployed as
id=N` and stores nothing, whatever changed in the source), the Mutator `id` differs
from the id on the Instances screen, or the components of the version exceed 32 MiB
together. Deploying leaves the developer-mode instance as it is, data included.

The Application Manager's four screens:

| screen | for |
|---|---|
| Packages | one row per app id at its newest deployed version: instantiate, send, publish |
| Instances | every instance of the mailbox: deploy, upgrade, delete, Reload Objects, New App |
| Roles | who may sign apps and who may install them in this mailbox |
| Grants | the object keys each app may send to the other apps (cross requests); remove one here |

Where an instance lives decides where its mutations go:

| instance | lives in | replicated to |
|---|---|---|
| developer mode | this replica only | nowhere |
| private | the mailbox | every replica of the mailbox |
| shared | every mailbox named as a user | every replica of each of them |

So convergence can only be observed on a deployed instance: a private one on two
replicas of the mailbox, or a shared one.

## Sending an app to other mailboxes

Packages, select the app, **Send**: recipients (comma-separated addresses), an op,
then the second **Send**, which mails one signed instantiation request with the app's
AppInfo and blobs. Success is `Instantiation request sent: <Name> <version> op=...`;
`Instantiation request not sent:` names the reason and mails nothing.

| op | the recipient gets | offered |
|---|---|---|
| `email` | an instance shared by sender and recipients that runs inside the message: the app's UI replaces the message body, after a **Run** prompt unless the recipient's mailbox already trusts the sender to sign apps | always |
| `mailbox` | an instance in the Apps folder of each recipient's mailbox, the recipients its users | when the sender holds the AppAdmin role mailbox-wide, or is the only recipient |

The sender's copy in Sent reports where each recipient stands: waiting, accepted, or
rejected with the reason.

An instance that runs an older version than the newest the mailbox knows gets
**Upgrade** on the Instances screen ("Select newer version"); it keeps its id and its
data.

## Releasing to the app store

A release is a deploy followed by a publish, done in the Application Manager of the
live instance (the owner's procedure):

1. Bump `static version` in `Mutator.mjs` (it must exceed every deployed version of the
   app id) and commit it. soba-chat's bumps, commit message `verbump`, raise the third
   and the fourth number together: `1.4.2.7` -> `1.4.3.8` -> `1.4.4.9`.
2. In `ui/`, `pnpm run build`: the release bundle into `assets/`.
3. Application Manager, **Instances**: select the app's instance, **Deploy**. Success
   is the toast `App Deployment OK! id=<package id>`.
4. Application Manager, **Packages**: select the new package (the id from step 3, the
   new version), **Publish**, then the **App Store** button that appears beside it.
   Success is the toast `<Name> <version> was queued for publication`; anything else
   means the publish did not go through.

Publishing mails the signed AppInfo to the store, `apps@api.sobamail.com`, which
answers with a delivery report on that message in Sent: `delivered` (stored, with the
sender as its publisher), `err-rejected-AppPublish-not_owner` (the app id belongs to
the first account that published it, for life), `err-rejected-AppPublish-core_app`
(ids under `core.app.sobamail.com` are reserved), `err-mismatch-sender-signer`, or
`err-invalid-AppPublish-…` naming what is malformed. A newer published version
upgrades the **mailbox** instances of every mailbox that runs an older one, in place,
on every replica; instances that run inside a message stay on the version they came
with.

Steps 3 and 4 can be driven over DevTools (`references/debugging.md`): the Application
Manager is the page `pages.mjs` lists as "App Store", instance id
`5K2OAGTONP2DNBDI133IMSSJ2OZ1`; its UI is soba-appstore (`Instances.svelte`,
`Packages.svelte`). Before Deploy, check that the instance's devel root
(`<profile>/apps/devel/<app id>`, shown under its row) resolves to the checkout just
built. Then, with `input.mjs` (each step a JSON array, e.g. `'[{"click":[x,y]},
{"wait":3000},{"shot":"out.png"}]'`): click the left nav's Instances, scroll
(`wheel`) to the app's row, click its radio, scroll back up, click Deploy, read the toast
off a `shot`; then Packages, the package's radio, Publish, App Store, a `wait` of a few
seconds, a `shot`. `query.mjs <instid> 'button'` and `'input[type=radio]'` give the
rects to click; the rows scroll, so query again after a wheel.

## Instance data on disk

```
<profile>/apps.db                      instances(instid, owner, appid, appname, rhash, ahash, mode)
<profile>/apps/data/XX/YYYY.../main.db one SQLite database per instance: app tables + _soba_* log
<profile>/apps/code/XX/<digest>.mjs    content-addressed deployed modules
<profile>/apps/assets/XX/<digest>/     deployed UI bundles
```

`XX` is the first two characters of the instance id or digest. See debugging.md for
the log tables and `scripts/mutlog.py` to read them.
