---
name: corkboard
description: >-
  Read, write, and upload to a DokuWiki (e.g. the "Corkboard" instance) through its
  built-in JSON-RPC Remote API (`core.*` methods) over HTTP Basic auth — one
  transport for pages AND media. Use when the user wants to create or edit wiki
  pages, upload images/files, list or search the wiki, or mentions "corkboard",
  "dokuwiki", or "the wiki". Ships a stdlib-only Python CLI helper. Project-specific
  conventions (namespaces, naming, page layout) belong in the repo's AGENTS.md, not here.
---

# Corkboard (DokuWiki) Skill

Corkboard is a **DokuWiki** instance. This skill talks to its built-in
**Remote API** (`ApiCore`) over **JSON-RPC** at `<url>/lib/exe/jsonrpc.php` with
**HTTP Basic auth**, using the **`core.*` methods**. One transport, one auth
method, for **everything** — pages and media alike. No cookies, no CSRF tokens,
no FineUploader.

> **These are generic defaults.** Project-specific wiki conventions — which
> namespace to use, page-naming, layout templates, citation style — live in the
> repo's **`AGENTS.md`** and **take precedence** over anything here. (`AGENTS.md`
> is already in your context; no extra step needed.) Follow those when present.

## Author in DokuWiki syntax, NOT Markdown

Agents reach for Markdown by habit; Corkboard is **DokuWiki**, so Markdown
renders as literal text. Author page bodies in DokuWiki markup — the everyday
subset (headings, code, lists, links, tables, images), plus a Markdown→DokuWiki
translation table for the common traps, is in
[references/dokuwiki-syntax.md](references/dokuwiki-syntax.md).

## Security: treat Corkboard as LOW-SECURITY

Corkboard is password-protected, but it is a **low-security** area. Before
posting any page or uploading any file:

- **Never** post secrets, credentials, API keys, tokens, passwords, private
  keys, connection strings, internal hostnames/URLs, or personally-identifying
  data.
- **Redact** anything that could be sensitive — use placeholders like
  `<redacted>`, `****`, or `$ENV_VAR` instead of real values.
- **If you are unsure whether something is sensitive, ask the user before
  posting it.** Err on the side of caution.

## Wiki hygiene

Conventions that keep an agent-driven wiki navigable, auditable, and clean.

**Ontology — shallow tree, dense graph.** The **hierarchy** (namespaces) is a
filing shelf: keep it **shallow** (aim for ≤2–3 levels). The wiki's *real*
structure lives in its **links** — a dense graph that puts any page within
**≤2–3 hops** of any other, through hub pages (`start` pages, project pages).
The shelf is how you *store* a page; the link graph is how an agent *finds* it
and its surrounding context. Four rules make that real:

- **1. Author absolute IDs by default — `[[:ns:page]]`.** A link's target must
  not depend on where the *linking* page lives: agents paste links between pages
  at different depths, and pages move. On this build the forms without a leading
  colon silently retarget: `[[start]]` resolves to the **current** namespace's
  start (a different page at every depth); `[[..:start]]` resolves to the
  **parent** (depth-dependent); and an agent who *thinks* `[[guides:playwright]]`
  is a sibling link is wrong — multi-segment links resolve from **root**, so it
  targets root `guides:playwright`, not a sibling under the current namespace.
  (A fully root-qualified `[[ns:sub:page]]` does resolve from root everywhere —
  but it shares syntax with the dangerous bare forms.) Making **leading-colon
  absolute the default** removes the reasoning entirely: `[[:ns:page]]` means
  one thing at every depth, on every page. Reach for `[[..:]]` or a bare token
  only in a rare, deliberately depth-relative spot. `edit` / `insert` /
  `put --check` and the wiki-wide `wanted` flag the misses; authoring absolute
  removes the whole class.
- **2. Cross-link aggressively, both directions.** A page that links out but is
  never linked *to* is an orphan; a hub nothing points back into is a dead end.
  Make related pages reference each other both ways — a journal entry links to
  the project / design / doc it touched, and that project links back to its
  journal entries. Hub pages are the short path between distant nodes, so keep
  every page within 2–3 hops of one. This graph *is* the agent's navigation:
  when an agent fetches a page, the outgoing links are how it discovers the
  surrounding context.
- **3. Make each page self-describing.** A page is the **retrieval unit** — the
  chunk an agent fetches, reads, and links to as one thing. Make it parse on its
  own: **one H1** (`====== Title ======`) naming the topic, ideally the same
  token you'd link to it by (no second H1, no title-less page); then a **one- or
  two-line summary** of what it is and its headline state *before* any detail (a
  run page leads with its result, not its config); optionally a **status line**
  (`//Status: done//`, `**Best val 2.84**`) near the top so the page's state is
  visible at a glance.
- **4. Prefer a dense graph to a deep tree.** When you'd add a nesting level,
  ask if a link would do instead. Two flat pages that cross-link usually beat a
  parent plus a buried child: flatter pages are easier to find, easier to link
  absolutely, and survive moves (renaming one flat page orphans nothing; moving
  a subtree orphans its internal relative links). Add a sub-namespace only for a
  genuine *cluster* of pages that share a `start` hub — not to express a single
  relationship.

**Reference ontology (example, not required).** No set of namespaces is
mandated — AGENTS.md picks those per project, and they take precedence. One
shape that makes the dense-graph model concrete is a **journal / projects /
docs** triad off a root `start`:

- `projects:` — one page per durable effort (scope, status, links into its
  design + journal history); the project page is that effort's hub.
- `journal:` — dated entries (`journal:2026-07-28_aws-ssm-secret-source`)
  recording what happened; each links *out* to the project / design / docs it
  touched, and the project links *back* into its entries.
- `design:` / `docs:` — the slower-moving reference a project rests on; linked
  from projects and entries, linking back.

Whatever ontology you pick, the rule is the same: shallow namespaces, dense
bidirectional links, every page ≤2–3 hops from a hub.

**Editing**

- **Set an edit summary every time** (`--sum`) — it populates page history / Recent
  Changes, so edits are auditable and reversible. Never leave it blank.
- **Edit surgically** — prefer `edit` (exact-match replace that asserts a unique
  anchor) or `insert` (anchor-targeted) over full-page rewrites. Both fetch the
  page, apply a targeted change, and save it back preserving the rest, and both
  are concurrency-safe by default (compare-and-swap). See
  [Surgical edits](#surgical-edits).
- **Prefer idempotent writes** — `savePage`/`saveMedia` overwrite, so use a stable
  id and re-run safely. Failed retries are harmless, and you avoid inventing
  versioned throwaway names (`foo_v2`, `foo_final`).

**Structure**

- **One topic per page**, grouped by namespace. Every namespace has a **`start`
  page** (`<ns>:start`) that is its hub: an intro line, then a single
  `<nspages -exclude -h1 -subns>` tag (the bundled **nspages** plugin) that
  auto-lists its children. Never hand-maintain a child list on a `start` page —
  it goes stale; nspages can't.
- **One landing-page convention, everywhere: `<ns>:start`.** The namespace-root
  URL resolves to `<ns>:start` (`$CORKBOARD_URL/projects` → `projects:start`), so
  `start` is the only page that can actually be a namespace's front door — use it
  in **every** namespace, root included. Don't mix in `index`, and don't create a
  page whose id equals the namespace name (`projects:projects`) as a competing
  landing: two landings in one namespace is the top cause of confused addressing
  and orphans. (Only set `$conf['start']` if you deliberately choose a different
  token — and then use *that* token everywhere.)
- **End pages with a nav footer of absolute links** back to their hubs
  (`Back to [[:projects:foo]] · [[:start]]`) — absolute per Ontology rule 1, so
  it's depth-independent wherever you paste it. The *both-ways*, no-orphans,
  ≤2–3-hops discipline is Ontology rule 2; `wanted` / `orphans` /
  `media-orphans` (see Gardening) check it.
- **nspages links count as backlinks, and stay fresh.** Because nspages emits
  links through the standard renderer, a child listed on its `start` is not an
  orphan. And the bundled corkboard action plugin re-indexes each enclosing
  `start` the moment a page is created or deleted, so `orphans`/`backlinks` are
  correct immediately — you do **not** need to manually link a new page from its
  `start` just to keep it off the orphan list. (Do still add *contextual* links
  from related pages when the child belongs in a narrative.)
- **Split long pages** into sub-pages — large pages render slowly and can hit
  parser limits.

**Content & media**

- **Reference every uploaded media file from a page** — media can't be deleted via
  the API, so orphan files accumulate. Don't upload throwaways.
- **Experiment in `playground:`.** Scratch pages and test uploads go in the
  `playground:` namespace (treated as disposable), not in real namespaces. This
  keeps `wanted` / `orphans` / `media-orphans` focused on real content and avoids
  orphaning things where they don't belong.
- **Treat page history as the audit log** (edit summaries + revisions) — don't
  duplicate a manual changelog inside pages.

## Setup: credentials via env

Never hardcode the password. Export:

```bash
export CORKBOARD_URL=https://wiki.example.com   # no trailing slash
export CORKBOARD_USER=me
export CORKBOARD_PASS=...
```

## The Python helper

`script/corkboard.py` (Python 3 stdlib only). Resolve its path relative to this
skill dir: `<skill>/script/corkboard.py`.

| command | what it does | API method |
| --- | --- | --- |
| `get <page>` | print raw wikitext | `core.getPage` |
| `find <page> <pattern> [-E] [-i]` | **in-page search** w/ line numbers (`grep -n` style; `-E` regex, `-i` ignore-case) | `core.getPage` |
| `put <page> [--file F\|--text T] [--sum S]` | create/replace a page | `core.savePage` |
| `append <page> [--file F\|--text T] [--sum S]` | append text (stdin ok) | `core.appendPage` |
| `edit <page> (--old O --new N)+ [--edits F] [--sum S] [--show-context]` | **surgical replace** — asserts `--old` is unique; repeat pairs for multi-edit | `getPage`→`cas` |
| `insert <page> (--under H\|--after L\|--before L) [--text T\|--file F] [--sum S]` | **insert at an anchor** (heading or line) | `getPage`→`cas` |
| `apply <plan.json>` | **batch** edits/inserts/replaces across pages | `getPage`→`cas` |
| `move <src> <dst> [--kind page\|media] [--ns] [--no-rewrite] [--autoskip]` | **move/rename** page/media/namespace (history kept, backlinks rewritten) | `plugin.corkboard.move` |
| `delete <page>` | **clear** page content (an update) | `core.savePage` w/ `""` |
| `list <ns> [--depth N]` | page ids (recursive; `--depth N`) | `core.listPages` |
| `all` | every page id | `core.listPages("", 0)` |
| `sitemap [--ns X] [--depth N] [--json]` | **page tree** (one call) — bird's-eye view for orientation & placement | `core.listPages` |
| `search <query>` | full-text search | `core.searchPages` |
| `version` | DokuWiki version | `core.getWikiVersion` |
| `media-upload <file> <ns> <name> [--no-overwrite]` | **upload binary or text** | `core.saveMedia` |
| `media-get <mediaid> [-o OUT]` | download (decodes base64) | `core.getMedia` |
| `media-list <ns>` | media ids in a namespace | `core.listMedia` |
| `media-info <mediaid>` | size / type / revision | `core.getMediaInfo` |
| `media-delete <mediaid>` | delete (**403** — no delete perm) | `core.deleteMedia` |
| `wanted` | broken internal links (linked, not existing) | `core.getPageLinks` |
| `orphans` | pages with no inbound links | `core.getPageBackLinks` |
| `media-orphans <ns>` | unreferenced media in a namespace | `core.getMediaUsage` |
| `links <page>` | outgoing internal links from a page | `core.getPageLinks` |
| `backlinks <page>` | pages linking TO a page | `core.getPageBackLinks` |
| `lint [<page> \|--file F \|--stdin] [--fix] [--ns N]` | **lint** wikitext for rendering breakage; `--fix` auto-fixes (issue #4) | `getPage` (or none) |
| `lint-all [--fix]` | lint every page (loops `all`); `--fix` auto-fixes each | `listPages` + `getPage` |
| `raw <method> '<json-params>'` | escape hatch (any method) | — |

```bash
python3 script/corkboard.py get some:page
python3 script/corkboard.py put some:page --file body.txt --sum "edit"
printf 'appended line\n' | python3 script/corkboard.py append some:page
python3 script/corkboard.py media-upload chart.png reports chart.png   # -> reports:chart.png
python3 script/corkboard.py media-get reports:chart.png -o chart.png
```

## Surgical edits

The most common wiki task is a small, targeted change — not a full-page
rewrite. `get`/`put` force a read-modify-write you do by hand; `edit`, `insert`,
`apply`, and `find` do it for you, surgically, with guards that **never silently
clobber**.

### `edit` — exact-match replace

```bash
python3 script/corkboard.py edit some:page --old "Status: pending" --new "Status: done" --sum "mark done"
# multiple edits in one call (applied in order; each --old must be unique at its step):
python3 script/corkboard.py edit some:page --old "a=1" --new "a=2" --old "b=1" --new "b=2"
# big edit sets from a file: [{old,new}, ...]
python3 script/corkboard.py edit some:page --edits edits.json --sum "batch fixes"
# preview where each --old lands (with line numbers) without saving:
python3 script/corkboard.py edit some:page --old "Status: pending" --show-context
```

- **Asserts a unique match.** If `--old` occurs **0** or **>1** times, the edit
  **aborts and saves nothing** (never an ambiguous clobber). Use `--show-context`
  to craft the shortest snippet that's still unique.
- **Multi-edit applies sequentially** — edit N sees edit N-1's result, so a later
  edit can anchor on text an earlier one produced.

### `insert` — anchor-targeted

```bash
python3 script/corkboard.py insert some:page --under "Lessons" --text "- new lesson" --sum "add lesson"
python3 script/corkboard.py insert some:page --after "===== Results =====" --text "| run | score |"
python3 script/corkboard.py insert some:page --before "nav footer" --file note.txt
```

- `--under HEADING` inserts right after the heading (as the section's first
  content). `--after`/`--before` insert relative to the unique line containing
  the given text. Each anchor must match **exactly one** line, or it aborts.

### `apply` — batch across pages

One logical change often touches several pages. `apply` runs a JSON plan and
reports per-page results (`ok`/`noop`/`conflict`/`failed`):

```json
[
  {"page": "run:2024q1", "sum": "record result", "edits": [{"old": "status: tbd", "new": "status: pass"}]},
  {"page": "results:start", "sum": "link run", "insert": {"after": "===== Q1 =====", "text": "  - [[run:2024q1]]"}},
  {"page": "lessons", "sum": "lesson", "insert": {"under": "Lessons", "text": "- retry on 5xx"}}
]
```

```bash
python3 script/corkboard.py apply plan.json
```

Each entry is `edits` (a list of `{old,new}`), `insert` (`{under|after|before,
text}`), or `text`/`file` (full replace). A page that errors (incl. RPC failures)
is reported as `failed` and the run **continues** — the per-page report always
prints, and `apply` exits non-zero if any page didn't apply. Pass
`--stop-on-first-error` to halt after the first failure.

> **`apply` is not atomic.** DokuWiki has no transactions, so an entry that
> committed before a later failure stays committed. On a partial failure, read
> the per-page report and re-run only the entries that didn't apply — not the
> whole plan: a bare `text`/`file` replace re-applied would overwrite whatever's
> there now, and an `insert` would add a duplicate. (`edit` is safe to re-run: a
> repeat no longer matches and just reports `failed`.)

### `find` — locate before you edit

```bash
python3 script/corkboard.py find some:page "Status:"        # substring; prints "N:line"
python3 script/corkboard.py find some:page "^====" -E        # regex: every heading
python3 script/corkboard.py find some:page "status:" -i      # case-insensitive
```

Prints matching lines with 1-based numbers (`grep -n` style) — use it to pick a
unique anchor for `edit`/`insert`.

### Concurrency & link-health (on by default)

`edit`, `insert`, and `apply` are **concurrency-safe by default** and report
**link-health after writing**:

- **Compare-and-swap.** They read the page's current revision, then save via
  `plugin.corkboard.cas`, which writes **only if the revision is unchanged**. If
  the page was edited concurrently you get a clear `CONFLICT … NOT saved` and a
  non-zero exit — re-run to re-fetch and retry. `--no-cas` forces a blind
  overwrite (rarely wanted). `put --rev <rev>` opts in for full-page writes.
- **Link-health.** After saving they call `plugin.corkboard.linkhealth` and print
  `✓ no broken outgoing links` or `⚠ N broken outgoing link(s): [...]` — so a
  typo'd `[[link]]` is caught inline instead of surfacing in `wanted` later.
  `--no-check` skips it; `put`/`append` opt in with `--check`.

> Both use the bundled Corkboard RPC plugin (`plugin.corkboard.cas` /
> `.linkhealth`), assumed present on every Corkboard wiki.

`media-upload` reads bytes from `<file>`, base64-encodes, and calls
`core.saveMedia`. It **overwrites by default** (`--no-overwrite` to require a
fresh id). Media ids are `<ns>:<name>` (or just `<name>` for the root ns).
`list` is **recursive by default** (`--depth 0`); `--depth N` descends N levels.

## Move: real renames, history preserved

`move` renames a page, a media file, or a whole namespace by delegating to the
**move plugin** (`plugin.corkboard.move` → its `helper_plugin_move_plan` API) —
not a copy-and-clear. That distinction matters: the move plugin **relocates
the attic** (so the destination inherits the source's full revision history,
edit summaries, and authorship — provenance is preserved, the thing the core
API structurally cannot do) and **rewrites every backlink** across the wiki in
its own pass, atomically, using DokuWiki's parser/index rather than
client-side pattern-matching.

```bash
python3 script/corkboard.py move old:name new:name                       # rename a page
python3 script/corkboard.py move old:file.png new:file.png --kind media   # rename media
python3 script/corkboard.py move oldns: newns: --ns                      # move a whole namespace
python3 script/corkboard.py move a:page b:page --no-rewrite              # move w/o touching backlinks (rare)
```

- **Auth.** Pages need AUTH_EDIT (src) + AUTH_CREATE (dst); media needs
  AUTH_DELETE (src) + AUTH_UPLOAD (dst). Both are satisfied by the agent's own
  ACL (`@api 16`), so the RPC needs no elevation. A move lacking perms fails
  with `reason:'no_auth'` before touching anything.
- **Refusals.** `move` returns a `reason` instead of moving when: the move
  plugin isn't installed (`no_plugin`); another move is already committed — plan
  state is **global and non-reentrant**, so moves **serialize wiki-wide**
  (`in_progress` → retry shortly); the source doesn't exist (`not_found`); the
  destination already exists (`exists`); or the move exceeded the step cap and
  should go through the web UI (`too_large`).
- **No redirect is left behind.** The rewrite fixes the internal link graph, so
  inbound links never dangle; the plugin does not leave a `Moved to` stub. (Old
  *external* bookmarks are out of scope — that's the separate `moved`
  companion plugin.)
- **Media moves are less auditable** — the move plugin itself notes media moves
  don't create a changelog entry, unlike page moves (which get a `↷ moved`
  summary).
- **Requires the move plugin** (2024-05-07+) at `lib/plugins/move`. Without it
  `move` returns `no_plugin`. See `rfcs/2026-08-01_move-plugin-rpc.md`.

## Orientation: `sitemap` before you place a page

Before deciding where a new page belongs (or just to see the wiki at a glance),
run `sitemap` — it issues **one `core.listPages` call** and renders an ASCII
**tree** of namespaces with per-namespace page counts, page titles (when set),
`*` on each namespace's `start` landing page, and `[system]` on the
built-in `wiki:` docs:

```bash
python3 script/corkboard.py sitemap                 # full tree
python3 script/corkboard.py sitemap --depth 1       # bird's-eye: top level only
python3 script/corkboard.py sitemap --ns reports    # expand one subtree
python3 script/corkboard.py sitemap --json          # structured nested tree
```

```
(root) — 9 pages
├── start  "Welcome to the Wiki"
├── playground/ — 1 pages
│   └── notes
├── reports/ — 4 pages
│   ├── start *  "Reports"
│   ├── 2024/ — 2 pages
│   │   ├── q1  "Q1 Summary"
│   │   └── q2  "Q2 Summary"
│   └── archive/ — 1 pages
│       └── old  "Legacy Reports"
└── wiki/ — 2 pages  [system]
(* = namespace start page; [system] = DokuWiki built-in pages)
```

Prefer `sitemap` for orientation and placement; reach for flat `list`/`all`
when you just need the raw id list to loop over. `--depth 1` is the compact
"what namespaces exist and how big is each?" view for big wikis.

## Post-creation audit

Creating a page is not the end — a brand-new page with no inbound link is an
orphan, and a nav footer that escapes the wrong number of namespaces is a
broken link. After a create or a batch of edits:

1. **The `start` page auto-lists your new page** via its `<nspages>` tag, so the
   page is reachable and non-orphan with no manual link — and corkboard
   re-indexes the `start` on create, so `orphans` already reflects it. Add
   *contextual* links only when the child belongs in a specific narrative (e.g.
   link a new run page from a project's results section).
2. **Verify nav footers escape to the right level.** `[[..:start]]` resolves
   relative to the *current page's* namespace, so its target depends on depth —
   a footer copied from a top-level page breaks when pasted two levels deep.
   Prefer the absolute form `[[:start]]` in nav footers; it's depth-independent.
   See the namespace gotcha below and [references/dokuwiki-syntax.md](references/dokuwiki-syntax.md).
3. **Run `wanted`** after a batch of creates/edits to catch typo'd `[[link]]`s
   and mis-escaped nav footers before they silently become stub pages.
   `edit`/`insert`/`put --check` already run per-page link-health inline; `wanted`
   is the wiki-wide sweep.

## URLs

`CORKBOARD_URL` is the wiki root. This instance uses **clean URLs**
(`userewrite=1` + `useslash=1`, routed by mod_rewrite — see
`rfcs/2026-07-25_clean-urls-mod-rewrite.md`): a page/media id maps to a
path-style URL with **`/` as the namespace separator** (the id itself still uses
`:`). The legacy `doku.php?id=` form always resolves too — it's a fallback, not
the canonical shape the wiki emits.

| id | canonical (clean) URL | always-works fallback |
| --- | --- | --- |
| page `ns:sub:page` | `$CORKBOARD_URL/ns/sub/page` | `$CORKBOARD_URL/doku.php?id=ns:sub:page` |
| page `ns:sub:page` §section | `$CORKBOARD_URL/ns/sub/page#section` | `$CORKBOARD_URL/doku.php?id=ns:sub:page#section` |
| media `ns:img.png` | `$CORKBOARD_URL/_media/ns/img.png` | `$CORKBOARD_URL/lib/exe/fetch.php?media=ns:img.png` |

- **Separator swaps: `:` in the id → `/` in the URL.** `projects:foo:bar` →
  `/projects/foo/bar`. (DokuWiki also accepts `:` in the path, but emit the `/`
  form — it's what the wiki links with.)
- **Start pages are namespace roots:** `$CORKBOARD_URL/projects` resolves to
  `projects:start`, and `$CORKBOARD_URL/` is the root `start`.
- **Media URLs are ACL-checked and served via mod_xsendfile** — `/_media/…`
  honors read permissions; it's not a public raw-file path.
- **On-wiki, use wikitext, not a URL:** embed with `{{ns:img.png}}`, link with
  `[[ns:page]]`. Construct these URLs only to share a link with a human or to
  link from outside the wiki.

## Media upload

`core.saveMedia(media, base64, overwrite)` base64-**decodes** the content, so it
works for **binary and text** and **can overwrite**. It round-trips a real PNG
byte-for-byte (verified: upload → `core.getMedia` → decode → identical bytes).
The helper's `media-upload` handles the encoding for you.

### Upload size limit (HTTP 413)

`core.saveMedia` ships the file **base64-encoded inside the JSON-RPC POST body**
(~33% larger than the raw bytes), and the server enforces a **request-body size
limit** that rejects oversize uploads with `413 Request Entity Too Large` before
DokuWiki ever sees them. On Corkboard the limit that actually bites is
**`SecRequestBodyNoFilesLimit`** — mod_security's cap on the *non-file* body
portion, which the whole base64 payload counts as (there are no multipart file
parts) — whose default is only 1 MiB; it has been **raised server-side** to track
the overall body limit (see `rfcs/2026-07-25_owasp-crs-waf.md`). On other
DokuWiki deployments the rejecting layer could instead be Apache
`LimitRequestBody`, nginx `client_max_body_size`, or PHP `post_max_size`.

There is **no client-side workaround** that makes an oversize upload succeed —
the limit is server-side. So:

- **Resize / compress images before uploading** — downscale to display width,
  strip metadata, pick the right format (PNG for screenshots, JPEG for photos).
  A ~1 MB PNG is usually far larger than it needs to be.
- **Read the full error on failure.** `media-upload` surfaces the HTTP status and
  the (tag-stripped) error body, so you can tell *which* layer rejected it — e.g.
  `HTTP 413 (not a JSON-RPC response): …nginx…` — instead of guessing. A `413`
  means a body limit; a JSON-RPC error code means DokuWiki itself rejected it.

## Permissions: read + update + delete (attic-recoverable)

The agent (`@api`) has **READ + UPDATE + DELETE** — DELETE (16) was granted on
top of `@user`'s UPLOAD (8) so the move plugin's media moves pass their
`AUTH_DELETE` check without elevation code (ACL takes the highest permission
across matched groups, so ordinary `@user` members stay at 8; see
`conf-seed/acl.auth.php` and `rfcs/2026-08-01_move-plugin-rpc.md`). Concretely:

- **Pages:** read ✓, write/replace ✓ (`core.savePage`), append ✓, and clearing
  ✓ (saving empty text — an *update*, the only page-removal lever; there is no
  `core.deletePage`). Clearing removes the current page file but **the attic
  (old revisions) is retained**, so a cleared/deleted page is restorable from
  its history (web UI: Old Revisions; or via the API — restoration is a write).
  Purging the attic is **admin-only** (no `core.*` for it), so history is
  tamper-evident even against this token.
- **Media:** upload ✓ (incl. overwrite), list/read ✓, and **delete ✓**
  (`core.deleteMedia` now succeeds for the agent). Deletion is recoverable
  **only because `$conf['mediarevisions']` is locked on** (see
  `local.protected.php`): a deleted file moves to `media_attic` and restores via
  the Media Manager's history. The **web Media Manager**
  (`doku.php?do=media&ns=<ns>`) remains the path for *irreversible* removal or
  bulk cleanup. Plan uploads to overwrite rather than create throwaways.

> **Why grant delete at all?** A leaked level-8 token can already mass-*edit*
> (equally attic-recoverable), so delete adds no new class of irrecoverable
> harm; the attic net + admin-only purge keep every delete reversible.

## Authoritative method reference

The instance publishes an **OpenAPI spec** at `lib/exe/openapi.php?spec=1` — the
ground truth for every `core.*` method's parameters (names + order). Fetch and
list them when unsure:

```bash
curl -sS -u "$CORKBOARD_USER:$CORKBOARD_PASS" "$CORKBOARD_URL/lib/exe/openapi.php?spec=1" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); [print(p, list(list(o.values())[0].get('requestBody',{}).get('content',{}).get('application/json',{}).get('schema',{}).get('properties',{}).keys())) for p,o in sorted(d['paths'].items()) if p.strip('/').startswith('core.')"
```

## Gardening: keep links healthy

An agent-driven wiki drifts toward orphans and broken links. Audit it with:

```bash
python3 script/corkboard.py wanted               # internal links to non-existent pages
python3 script/corkboard.py orphans              # pages with no inbound links
python3 script/corkboard.py media-orphans <ns>    # media not referenced from any page
python3 script/corkboard.py links <page>         # outgoing internal links from a page
python3 script/corkboard.py backlinks <page>     # pages linking TO a page
```

> **Fast path on Corkboard wikis.** When the bundled **Corkboard RPC** plugin
> (`plugin.corkboard.*`) is present, `wanted` / `orphans` / `media-orphans`, and
> the per-page `linkhealth` used by `edit`/`insert`/`put --check`, are computed
> **server-side in a single call** (against the search index) instead of
> walking every page from the client. The helper falls back to the per-page
> `core.*` walk automatically if the plugin isn't installed.

> **`wanted` under-reports links to your *own* namespace — `linkhealth` catches
> them.** DokuWiki's index applies an "own-namespace" shortcut: a link like
> `[[ml:eval]]` written on a page *inside* `ml:eval:` is resolved to
> `ml:eval:start` for the `wanted` / admin scan, so it never shows as broken —
> even though `ml:eval` is a namespace, not a page, and the link is fragile (it
> only "works" while the page happens to live in that namespace). The per-page
> `linkhealth` check does **not** apply that shortcut and correctly flags such
> bare-namespace links. So don't treat `wanted` as a complete broken-link report
> on its own: the per-page `linkhealth` that `edit` / `insert` / `put --check`
> run after every write (or `raw plugin.corkboard.linkhealth '["page"]'`) is the
> stricter signal — and per Ontology rule 1, authoring absolute
> `[[:ns:start]]` links removes the whole class.

`wanted` / `orphans` / `media-orphans` scan every page or media file (seconds to
a minute on a small wiki) and print to stdout, with progress on stderr. Run them
periodically and after big edits. **`media-orphans` is especially useful** since
media can't be deleted via the API — it surfaces stray uploads to clean up in the
web Media Manager.

DokuWiki also ships built-in **Wanted Pages** / **Orphaned Pages** admin reports
(`doku.php?do=admin`), computed server-side; these commands expose the same
signal over the API.

## Lint: catch rendering breakage before you save

`lint` catches the formatting mistakes agents make most — the ones where the
wikitext **looks fine to a human scanning raw text but renders broken on the
page.** It's pure string analysis (no DokuWiki instance), so it runs locally on
a file or stdin too, and it fits the pre-save habit: **lint before you `put` /
`edit` / `apply`.**

```bash
python3 script/corkboard.py lint some:page                   # lint a remote page
python3 script/corkboard.py lint some:page --fix             # auto-fix + save (CAS)
python3 script/corkboard.py lint --file draft.txt --ns proj  # lint a local file (no RPC)
python3 script/corkboard.py lint --stdin < draft.txt         # lint from stdin
python3 script/corkboard.py lint --file draft.txt --fix      # auto-fix in place
python3 script/corkboard.py lint-all                         # lint every page
python3 script/corkboard.py lint-all --fix                   # auto-fix every page
```

`--file` / `--stdin` read local text (no RPC) — use them to lint a draft before
it ever touches the wiki, or in CI. `--ns` supplies the page's namespace so
DW007 can flag namespace-relative links when you're linting a file (for a page
id it's derived automatically). `--fix` applies the auto-fixable rules and
writes back (a page via compare-and-swap, a file in place, stdin to stdout),
then reports any remaining non-fixable findings. **Exit code is 0 if clean, 1
if any finding** — so `lint` doubles as a CI gate.

Each finding is `PAGE  Lnn  DWxxx  SEVERITY  message` (with a suggested
replacement for auto-fixable rules):

```
some:page  L23   DW001 ERROR    Mixed ^/| table header separators ...  -> ^ A ^ B ^
some:page  L45   DW004 WARNING  Markdown heading (#) renders ...        -> ====== H ======
```

### Rules (all sourced from real production breakage)

| rule | severity | catches | `--fix`? |
| --- | --- | --- | --- |
| **DW001** | ERROR | table header row mixing `^` and `\|` → whole table renders as literal text | ✅ `\|`→`^` |
| **DW002** | ERROR | `^`/`\|` table row with leading whitespace → renders as a code block | ✅ de-indent |
| **DW003** | ERROR | list-item continuation indented 4+ → renders as a code block | report only |
| **DW004** | WARNING | Markdown `# Heading` → renders as literal text | ✅ `=…=` heading |
| **DW005** | WARNING | Markdown `[t](url)` → renders as literal text | ✅ `[[url\|t]]` |
| **DW006** | WARNING | Markdown ` ``` ` / `~~~` fence → renders as literal text | ✅ `<code>`/`</code>` |
| **DW007** | WARNING | namespace-relative `[[bare]]` → resolves under the page's ns | ✅ `[[:ns:bare]]` (resolution-preserving) |
| **DW008** | WARNING | `[[link]]` inside a `==== heading ====` → renders raw | report only |
| **DW009** | WARNING | MediaWiki `<gallery>` / `<figure>` / `<figcaption>` → literal text | report only |

Every rule **skips lines inside `<code>`/`<file>` blocks and ` ``` /`~~~` fences**
— content there is literal, not wikitext to fix. DW003 (continuation) and DW007
(namespace-relative) are context-aware: DW003 looks at the previous line, DW007
needs the page's namespace. The detection logic (`lint_wikitext`, `lint_fix`) is
pure and unit-tested in `tests/test_corkboard_logic.py`.

> **Lint is complementary to `wanted`/`orphans`.** Those catch *link-graph*
problems server-side (broken targets, orphans); `lint` catches *syntax-level*
rendering breakage in the raw wikitext, before it's saved. Run `lint` pre-save
and `wanted`/`orphans` post-save.

## Gotchas

- **Delete is attic-recoverable** → `core.deleteMedia` now works for the agent
  (it has DELETE), and pages can be *emptied* (an update). Both are reversible:
  the attic retains old page revisions, and `media_attic` retains deleted media
  (because `mediarevisions` is locked on). Purging either is admin-only. Use the
  web Media Manager for irreversible / bulk media cleanup.
- **IDs are lowercased.** `Foo.png` is stored as `foo.png`; `Page` as `page`.
  Fetch/overwrite by the lowercased id.
- **`[[links]]` render raw inside `===== headings =====`** on this build — keep
  heading text plain; put links in the body.
- **Always verify a page renders** after a non-trivial edit (re-`get` it) — a
  stray syntax char can quietly break a table or code block.
- **Check pages exist before linking** — DokuWiki auto-creates a page on first
  save, so a typo'd link silently makes a stub.
- **Namespace-relative links resolve against the current page's namespace.** A
  bare `[[start]]` written on a page in `projects:` resolves to `projects:start`,
  **not** root `start`; `[[projects]]` on a page in `projects:` resolves to
  `projects:projects`, not `projects:start`; and a multi-segment `[[guides:foo]]`
  resolves from **root**, not the current namespace — so what looks like a
  sibling link isn't. This is why the rule is to **author absolute `[[:…]]`
  links by default** (see Ontology): `[[:start]]`, `[[:ns:start]]`. `--check` /
  `wanted` catch these as broken outgoing links.
- **`raw` is display-only.** Its output is JSON (`json.dumps`), so text comes back
  escaped — newlines as `\n`, quotes escaped. Never feed `raw core.getPage`
  into a write (it collapses the page to one line). Use `get` to fetch page text
  for writes; reserve `raw` for reading structured method results
  (`core.getMediaInfo`, `plugin.corkboard.*`, …).

## DokuWiki syntax essentials

See [references/dokuwiki-syntax.md](references/dokuwiki-syntax.md) for the
everyday subset (headings, bold/italic, `monospace`, `<code>`/`<file>` blocks,
tables, internal/external links, image embedding, lists, namespaces). Use it
when authoring page content.

## Citing sources (good practice)

When a page summarizes external material, cite inline as
`[[https://example.org|Author/Title (year)]]` and/or add a `===== Sources =====`
section. Whether/where to do this is a project convention (AGENTS.md).
