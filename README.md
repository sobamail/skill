# sobamail-app

A [Claude Code](https://claude.com/claude-code) skill for building, extending and
debugging [Sobamail](https://sobamail.com/) apps: `Mutator.mjs` backends running in
the soba runtime, their `sobamail.com/module/*/v1.mjs` object modules, and the Svelte
UIs that talk to them over `/api/v2/object`.

## Install

Clone this repository into a skills directory and keep the folder name `sobamail-app`:

```sh
# for every project
git clone <this repo> ~/.claude/skills/sobamail-app

# or for one project
git clone <this repo> <project>/.claude/skills/sobamail-app
```

Claude Code picks it up on the next session. The skill triggers on its own when the
task mentions a Mutator, the `soba` global, object keys, structured messages, the
mutation log and similar; `/sobamail-app` loads it by hand.

## Contents

| path | what it is |
|---|---|
| `SKILL.md` | how a click flows from the UI to every replica, the recipe for any backend change, the replicated vs non-replicated rule, the boolean rule, mail-driven apps, UI and wire format, debugging, dev and deploy |
| `references/app-anatomy.md` | copyable shapes: Mutator statics, modules and namespaces, object classes, the two registration maps, table declarations and every check operator, dispatch, request/response pairs, deletes, the shared-app sender and gating rules |
| `references/runtime-api.md` | every `soba.*` call with signature and non-deterministic markers, plus the base module exports |
| `references/platform-concepts.md` | vocabulary: mailbox, replica, app, instance, mode, computer, object key, mutation graph, system apps |
| `references/wire-and-ui.md` | the SMC key table, the single endpoint and its status codes, the event stream, cross requests to other apps, launch fragments, the shared `Response.ts`, the Svelte component pattern, the Vite devel build |
| `references/dev-and-deploy.md` | developer mode, the tutorial sequence, hashes, deployment, instantiating and sending an app, releasing to the app store, where instance data lives |
| `references/debugging.md` | finding an instance; the `_soba_mut1` mutation log and its bookkeeping tables, column by column; observing and driving a running app over Chromium DevTools: the scripts, what to grant, recipes |
| `scripts/mutlog.py` | lists instances from a profile's `apps.db` and prints an instance's mutation log decoded (read-only) |
| `scripts/gen-hash.py` | prints the `?sha224=` import pin of a module file |
| `scripts/devtools/*.mjs` | list Sobamail's pages, then screenshot, query, watch and drive an app's page in the running client |

## Scripts

The two Python scripts need Python 3. `mutlog.py` decodes payloads with the `msgpack`
package when it is installed and prints hex otherwise. The DevTools scripts need Node
22 or later and no packages, and a Sobamail Desktop with **Enable CEF Remote
Debugging** turned on (Tools, Options, General, Connection).

```sh
python3 scripts/mutlog.py ~/.local/share/Soba/<profile>/m-<id>            # list instances
python3 scripts/mutlog.py <profile> --app contacts.app.sobamail.com --summary
python3 scripts/mutlog.py <profile> --app contacts.app.sobamail.com --tail --limit 20 --parents
python3 scripts/gen-hash.py sobamail.com/module/myapp/v1.mjs
```

## License

BSD 3-Clause, see `LICENSE`.

## Sources

Distilled from the Sobamail developer documentation, the runtime's skeleton and base
module, the open-source Contacts, Calendar and Mailbox Manager apps, and live
instance databases. Where a mutation-log column meaning is
inferred rather than documented, `references/debugging.md` says so.

Example apps to read alongside this skill:

- Runtime skeleton and base module: https://github.com/sobamail/base
- Mailbox Manager: https://github.com/sobamail/mbmgr-user and
  https://github.com/sobamail/mbmgr-dept
- Contacts (address book): https://github.com/sobamail/contacts
- Calendar: https://github.com/sobamail/calendar
