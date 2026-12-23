# Changelog

All notable changes to Lumina-Wiki are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [1.16.1] - 2026-12-23

### Changed

- The README and the npm page link to the website, https://lumina.luuhieu.me.

## [1.16.0] - 2026-12-23

### Added

- Setup by your AI assistant: open your AI tool in a folder of documents and
  paste the message from the README, or the link to the repository. The
  assistant checks what your computer needs, sets up Lumina-Wiki, and shows
  you a plan before it moves any document into place. The steps it follows
  are in `docs/agent-install.md`.
- Wiki viewer: `/lumi-view` starts a small local page and gives you its
  address. The page shows the wiki three ways: a map of the pages and how
  they relate, a list of every page, and a reader for the open page. Nothing
  can be changed from it.
  - The map colors pages by type, or by cluster of closely linked pages. One
    filter box narrows it: `type:`, `rel:`, and `conf:` keep pages and
    relations by kind, a leading `-` hides them, and plain words match page
    titles.
  - A search box above the page list finds a page by its title.
  - Pages that the wiki's checks point at carry a mark in the list, and the
    reader shows what each check says. The viewer fixes nothing; that stays
    with `/lumi-check`.
  - The viewer runs only while its command runs and answers on this computer
    only. It reads the wiki from disk at each request, so reloading the page
    shows the latest state.
  - A wiki made by an earlier version gets the viewer the next time you run
    `npx lumina-wiki@latest install` in it.
  - `/lumi-help` mentions the viewer once the wiki has a page.

### Changed

- The package now holds a built script for the viewer page, with the
  licenses of what it contains in `THIRD-PARTY-NOTICES.md` beside it.
  Installing still runs no build step and adds no dependency. The script is
  rebuilt and compared in CI on every pull request and before every publish.

## [1.15.5] - 2026-10-03

### Fixed

- Project mode: `status` now reports a doc `stale` when its fact file holds a
  malformed fact (unknown `kind`, missing field). Before, the doc read as
  `fresh` while the graph silently dropped that fact, so a hand edit or bad
  merge could remove a relation from every query without failing the CI check.

## [1.15.4] - 2026-10-02

### Changed

- Project mode: the `<!-- lumina:project -->` block in `CLAUDE.md` and
  `AGENTS.md` no longer names the lumina-wiki version, so upgrading no longer
  rewrites those files. The installed version stays in
  `_lumina/project/install.json`. The first upgrade to this version removes
  the version from the block once.

## [1.15.3] - 2026-10-02

### Changed

- Project mode graph view: nodes are colored by community (clusters of
  densely linked nodes, found with Louvain) and links take their source
  node's color. A new Communities panel lists each community by its
  most-linked node, with its size and a checkbox to show or hide it.
  Communities settle into separate clusters. "Color by" in Settings switches
  back to meta-type colors. Darker background.

## [1.15.2] - 2026-09-30

### Fixed

- Scheduled discovery: feed items without an arXiv id each get their own file
  in `raw/discovered/<date>/<feed-id>/` instead of all overwriting
  `rss-unknown.json` ([#70](https://github.com/tronghieu/lumina-wiki/issues/70)).
  Items lost before this fix are marked as seen. To fetch them again, delete
  `_lumina/_state/feeds/<feed-id>.json` and that feed's entry in
  `_lumina/_state/discovery-runner.json`, then rerun discovery.

## [1.15.1] - 2026-09-30

### Added

- Project mode: `project.mjs status --fail-on changed,stale,never-ingested`
  exits 1 when any doc is in one of the listed states, so CI can catch docs
  edited without an ingest. The report on stdout is unchanged.
- Project mode docs: a team workflow for branches and pull requests (commit
  facts with doc edits, never hand-merge a fact file, merge `project.yaml`
  changes first) and a CI example, in the user guide and in the installed
  `_lumina/project/PROJECT.md`. See
  [docs/user-guide/project-mode.en.md](docs/user-guide/project-mode.en.md).

## [1.15.0] - 2026-09-29

### Added

- Project mode: `npx lumina-wiki install --mode project` builds a typed graph
  over a repo's own docs (decisions, requirements, rules, processes) instead
  of a new wiki, with six skills for setup, ingest, ask, check, verify, and
  view (`lumi-project-*`).
  - `lumi-project-setup` asks for a reply language and style (optional),
    saved to the gitignored `_lumina/config/user.config.yaml` that every
    project skill follows, and offers to start ingest once the config is
    written.
  - `lumi-project-ingest` updates only docs that changed or went stale, by
    default. On hosts with subagents, batches of more than 20 docs run in
    parallel: docs are sorted by type into clusters of at most 25, one
    approval covers the plan, a failed cluster doesn't stop the others, and
    missed docs get one automatic retry. It ends by regenerating the graph
    view and printing its link.
  - `lumi-project-ask` reads the doc text it cites to answer content
    questions, and falls back to a doc search when nothing in the graph
    matches.
  - `project.mjs status` reports each doc's `metaType` and project `type`.
  - `facts-prune` removes committed fact files for docs deleted from disk; a
    doc merely excluded from scope, or renamed and not yet re-ingested,
    keeps its facts.
  - The Decision lifecycle includes `rejected`.
  - Lint reports non-string frontmatter id/relation values (P21) instead of
    dropping them.

  See
  [docs/user-guide/project-mode.en.md](docs/user-guide/project-mode.en.md).

## [1.14.0] - 2026-09-17

### Added

- Topic pages now keep a dated, append-only timeline of sources that arrive
  after the topic was last refreshed; `/lumi-ingest` appends to it
  automatically and `/lumi-research-topic` refresh folds the entries into the
  summary and marks it current. Lint L21 warns when a topic summary is behind
  its timeline.
- Citations to works not yet in the wiki are recorded and linked
  automatically when that work is ingested (`add-citation-by-id`,
  `resolve-pending-citations`). Lint L22 lists the ones still waiting, as
  information only.
- `/lumi-edit` records why a claim was corrected and adds a correction entry
  to the topics the page belongs to; `/lumi-research-topic` refresh proposes
  conflicting-claim pairs for confirmation; `/lumi-ask` reads topic summaries
  before individual sources.

## [1.13.2] - 2026-09-15

### Changed

- Lumina-Wiki now requires Node.js 24 or later, the only version CI tests
  (#57). Node 20 is end-of-life. On Node 20 or 22, npm prints an
  `EBADENGINE` warning and installs anyway, but those versions are no longer
  supported.
- Removed the `wiki.slug_style` and `wiki.graph.edge_types_core` keys from
  `_lumina/config/lumina.config.yaml`. Nothing read them, so editing them had
  no effect. The next install or upgrade drops them from existing configs
  (#49).
- The installer and `wikis doctor` now read the workspace directory list from
  one place, so they cannot drift apart (#48).

## [1.13.1] - 2026-09-14

### Fixed

- Lint now fails visibly when `wiki/graph/edges.jsonl` cannot be read instead
  of treating the graph as empty (#54). It also reports dangling citation
  endpoints in `wiki/graph/citations.jsonl` as L20 errors and never rewrites
  those citations automatically (#53).
- `lint --fix` now replaces a required YAML key with no value in place rather
  than appending a duplicate key (#46), and its L03 rename repair updates
  qualified wikilinks while leaving fenced examples unchanged (#45).
- Citation types are rejected inside `removeEdge` and `replaceEdge`, keeping
  their helper APIs aligned with CLI validation (#47). Lint messages now use
  plain field wording rather than internal implementation vocabulary (#55).
- Development Python setup now uses a virtual environment and the repository's
  requirements file (#51).

## [1.13.0] - 2026-09-12

### Added

- Lint check L18: warns when a page's frontmatter `id` no longer names the
  file it lives in. This is the only way to find a wiki damaged by the L03
  rename bug fixed below — a page whose `id` had drifted from its filename
  gave no other visible symptom. Never auto-repaired: resolving it means
  deciding whether to fix the `id` or rename the file, which only a person
  can judge. The pre-v0.1 legacy `id` form (`<own-entity-dir>/<slug>`) is
  still tolerated and left alone, but only when the prefix matches the
  page's own entity type — `id: sources/foo` on a page in `concepts/` names
  the wrong page type and is reported.
- Lint check L19: flags a citation that was written into
  `wiki/graph/edges.jsonl` as a `cites`/`cited_by` row instead of
  `wiki/graph/citations.jsonl` — the corruption the `add-edge` bug fixed
  below could produce. `lint.mjs --fix` now migrates each affected row into
  `citations.jsonl`, always storing it as the `cites` direction (a
  `cited_by` row has its endpoints swapped on the way in) and deduping
  against citations already recorded there. Endpoints are resolved the same
  way checks L05 and L17 resolve them, so a legacy bare-slug citation
  (`src-a` rather than `sources/src-a`) migrates correctly. A row whose
  endpoint no longer names a real wiki file is left in `edges.jsonl` and
  reported unfixable rather than silently moved somewhere nothing checks.

### Fixed

- `/lumi-init` (`wiki.mjs init`) was silently skipping `wiki/readings/` when
  scaffolding a fresh workspace, even though `npx lumina-wiki install`
  always created it and the reading-notes ingest path writes into it — the
  hardcoded directory list backing `init` had drifted out of sync with the
  schema. Fresh workspaces created via `/lumi-init` now get all seven core
  directories.
- `wiki.mjs set-meta <slug> <key> ''` silently turned a string field into an
  empty list instead of setting it to an empty string: writing an empty
  value produced a bare `key:` line, which the frontmatter reader treats as
  the start of a list, so the very next read came back as `[]` while the
  command still reported success. Setting a field to `''` now round-trips
  as an actual empty string.
- `/lumi-check` (lint check L17) flagged every edge written with a bare
  slug (e.g. `add-edge src-a related_to src-b`) as a dangling reference,
  even when the target page existed, because L17 compared endpoints against
  a set of full wiki-relative paths without resolving bare slugs first —
  any hand-written or bare-slug edge failed lint on an otherwise-healthy
  wiki. L17 now resolves endpoints the same way broken-wikilink check L05
  does, and an ambiguous bare slug is reported with the candidates it
  matches instead of being reported as matching nothing. That resolution is
  restricted to bare endpoints: an endpoint that already names a directory
  (`sources/lora`) must match exactly, so a deleted page is no longer
  silently resolved to an unrelated file that happens to share its basename
  (`concepts/lora`). Wikis that were lint-clean only because of that
  fallback will see new L17 findings after upgrading — those edges were
  always dangling.
- `wiki.mjs checkpoint-read` and `checkpoint-write` interpolated their
  `<skill>` and `<phase>` arguments straight into a filename with no
  validation, so a value containing `/` or `\` in either argument escaped
  `_lumina/_state` entirely: `checkpoint-write '../../../ESCAPED' phase1
  file.json` wrote three directories above the project root, and
  `checkpoint-read '../../../OUTSIDE' x` printed the contents of an
  arbitrary JSON file to the caller. `<phase>` is not a hypothetical risk —
  the ingest skill passes it the basename of whatever file the user dropped
  into `raw/`. Both commands now reject a `skill`/`phase` value containing
  `/`, `\`, or a NUL byte with exit code 2; ordinary basenames (spaces,
  dots, parentheses — e.g. `Paper (2017).pdf`) are unaffected, and a
  project mounted at a filesystem root (POSIX `/`, or a Windows drive root)
  is handled correctly rather than having every checkpoint path rejected.
- `/lumi-check` (`lint.mjs --fix`) could silently destroy a page while
  repairing a non-kebab-case filename (check L03): if two pages' basenames
  kebab-cased to the same slug, renaming the second one overwrote the
  first with no warning — exit 0, `fix_applied: true`, the first page's
  contents gone. `--fix` now refuses the rename when the destination name
  is already taken and leaves the finding standing with an explanation for
  a person to resolve — merge the two pages, or rename one by hand.
- `/lumi-check` (`lint.mjs --fix`) also aborted the entire run partway
  through when more than one non-kebab-case filename needed repair in the
  same pass: the file list was captured before any rename happened, so
  once the first rename moved a file, the next finding's pass tried to
  re-read the now-missing old path and threw — exit 3, no JSON on stdout,
  and every later finding left unrepaired with no indication why. All L03
  renames in a run are now planned and applied together in a single pass.
- The L03 rename fixer built its new filename with a kebab-case transform
  that stripped non-ASCII characters instead of decomposing them, so a
  page named e.g. `Nhà-Nguyễn.md` was renamed to `nh-nguyn.md` — not the
  name `wiki.mjs slug` would ever produce for that title, and not
  reversible. The fixer now shares the exact slug logic `wiki.mjs slug`
  uses, verified unchanged over 20,000 sample inputs.
- Two more L03 edge cases: a basename made entirely of punctuation (e.g.
  `___.md`) kebab-cased to an empty string and was renamed to `.md`,
  removing the page from the wiki outright; and a page's own `id` field
  was never updated after a rename, so its frontmatter kept naming a file
  that no longer existed — invisibly, since L03 stops firing once the
  filename itself is kebab-case. An all-punctuation basename now refuses
  the rename instead of erasing the page, and the fixer updates `id` (and
  any legacy `slug`) to match the new filename.
- If a file `--fix` was renaming for L03 turned out not to be writable,
  the resulting error used to escape and abort the entire lint run,
  discarding every other finding's results. The error is now caught per
  file and reported against that specific finding instead.
- `/lumi-check` (`lint.mjs --fix`) rebuilt `wiki/index.md` (check L09) from
  a file listing captured before any L03 renames in the same run, so a
  single `--fix` pass could leave the index pointing at filenames the
  renames had just changed. L09 now renders from the post-rename file
  list.
- `wiki.mjs add-edge` and `batch-edges` accepted the citation edge types
  `cites`/`cited_by` and wrote them into `wiki/graph/edges.jsonl` as
  ordinary graph edges — `remove-edge` and `replace-edge` had refused these
  types since they were written, but the guard was never added to the
  commands that create edges. The rows were unrecoverable through any
  supported command (`remove-edge` refuses the type; `remove-citation`
  only reads `citations.jsonl` and reports `{"removed":0}`) and invisible
  to `read-citations`, which never looks at `edges.jsonl` — so a citation
  recorded this way silently vanished from the citation graph while
  corrupting the edge graph, with no lint check ever looking for it.
  `docs/project-context.md` had documented this as intended design; that
  has been corrected. `add-edge` and `batch-edges` now reject citation
  types the same way `remove-edge`/`replace-edge` already did. No shipped
  skill ever called `add-edge` with a citation type, so no working
  workflow is affected.
- Lint checks L06, L07, and L08 now treat `cites`/`cited_by` rows in
  `edges.jsonl` as belonging to the citation graph, not the edge graph, so
  they no longer try to auto-repair them as ordinary edges — which would
  otherwise recreate the exact `cited_by` corruption the `add-edge` guard
  above exists to prevent. L17 still checks citation rows, since a citation
  pointing at a deleted page needs to be caught before L19 migrates it into
  `citations.jsonl`, a file no other check reads. L06 and L07 also re-derive
  their edge list from the content actually being written in a `--fix`
  pass, so a single pass converges instead of reverting the L19 migration
  it had just applied.
- The `citations.jsonl` reader treated any read error as "file empty"
  rather than only a missing file. Because `--fix` rewrites that file
  wholesale, a `citations.jsonl` that was merely unreadable — not absent —
  had every citation it already held replaced with just the rows written in
  that run. Only a missing file is now treated as "nothing recorded yet."
- `lint.mjs`'s own copy of `atomicWrite` was missing the `fd.datasync()`
  call this project's durability guarantee depends on, despite a docstring
  claiming it already happened — so every `lint.mjs --fix` write skipped
  the fsync every other write path uses. Consolidating the duplicated
  helper definitions into one shared implementation closed this gap;
  `--fix` output is otherwise unchanged.
- `lint.mjs --suggest` truncated the list of valid values it printed for
  an enum field instead of showing all of them, and `fetchSource('rss')`
  crashed via `spawnSync(undefined)` instead of raising a clear error when
  no RSS fetcher was configured.

### CI

- Bumped `actions/checkout` (v4 to v7), `actions/setup-node` (v4 to v7),
  and `actions/setup-python` (v5 to v7), which GitHub now force-runs on the
  deprecated Node 20 Actions runtime otherwise.
- Moved the test matrix from Node 20 to Node 24 across Ubuntu, macOS, and
  Windows. Node 22 stays excluded (an upstream `node:test`
  structured-clone IPC bug). `engines.node` in `package.json` stays
  `>=20.0.0` so existing installs on older Node are not locked out, which
  means Node 20 to 23 are declared-supported but no longer covered by CI
  (tracked in issue #57).
- Corrected several CI-process references in `docs/project-context.md`,
  `docs/project-overview-pdr.md`, and `docs/project-roadmap.md` that had
  gone stale after the Node 24 move — including a step count, Python
  version, and idempotency-scenario count that no longer matched `ci.yml`.

### Migration

- If your workspace was created with `/lumi-init` (rather than
  `npx lumina-wiki install`) before this release, it may be missing
  `wiki/readings/`. Re-run `/lumi-init` (idempotent) or create the
  directory by hand before using the reading-notes pack.
- If your wiki has any `cites`/`cited_by` rows in `wiki/graph/edges.jsonl`
  from before this release, run `node _lumina/scripts/lint.mjs --fix` (or
  `/lumi-check`) to migrate them into `citations.jsonl` automatically.
- If your wiki relied on lint check L17 staying quiet about a
  directory-qualified edge whose target page was deleted but shared a
  basename with an unrelated file elsewhere, expect a new L17 finding for
  it after upgrading — it was always dangling.
- `wiki.mjs add-edge`/`batch-edges` now reject `cites`/`cited_by`, and
  `checkpoint-read`/`checkpoint-write` now reject `skill`/`phase` values
  containing `/`, `\`, or NUL. Both previously succeeded. Any automation of
  your own that relied on either will now exit non-zero instead of
  corrupting the graph or escaping the project root.

## [1.12.0] - 2026-08-12

> This release also carries everything prepared for 1.11.0 on 2026-07-27:
> that version was bumped and documented but never tagged, so it never
> reached npm. The last published version was 1.10.1.

### Added

- Pre-release publishing channel. A tag whose version carries a pre-release
  identifier (`v1.12.0-next.0`, `v1.12.0-rc.1`) now publishes to an npm
  dist-tag of that name instead of `latest`, so a build can be handed to
  testers with `npx lumina-wiki@next install` without touching what everyone
  else installs. The channel is derived from the version alone — an
  identifier that cannot be read as one fails the publish rather than
  guessing — and such releases are marked as pre-releases on GitHub.
  Documented in `docs/DEVELOPMENT.md` §6.
- Published packages now carry npm provenance. Every publish from the
  release workflow is signed with its OIDC identity, so npm records which
  repository, commit and workflow run produced the tarball; `npm audit
  signatures` verifies it and npmjs.com links back to the build. This does
  not block a publish made with a stolen token — npm still accepts an
  unsigned one — but such a package arrives with no attestation at all,
  and that absence is visible to anyone who looks.
- The six page templates above now match the wiki's frontmatter rules
  exactly, and a new automated test compares every template against the
  schema so they can't silently drift out of sync again.
- `lint.mjs --fix` recovers more on its own now: an empty list for
  list-type fields, a date recovered from an older field name or the
  file's own save timestamp, a page's `id` recovered from an older field
  name or its file path, its `type` from the folder it lives in, and its
  title from the page's own heading. Where no safe value exists — a
  publication year, an importance rating — it leaves the field reported as
  missing instead of guessing, so a wrong value never quietly passes as
  fixed.
- `lint.mjs --fix` gained two further repairs: it corrects fields holding
  the wrong kind of value (including rebuilding a page's source list and
  related-concepts list straight from the link graph, which already held
  the real answer), and it fixes wiki links that are missing their folder
  name whenever exactly one page could be the intended target — never when
  more than one page could match.
- `lint.mjs --suggest` now actually does something. It had been accepted as
  a flag since it shipped but silently did nothing; it now lists a concrete
  next step for every finding the automatic repair could not resolve on its
  own.
- `lint.mjs --fix` now clears out an old field name once its replacement is
  confirmed to hold the same information — for example, once a page's `id`
  is in place, a leftover, older `slug` field carrying the identical value
  is removed instead of being reported forever. "Matches" now also covers
  the most common near-miss found in real wikis: an `id` that names both
  its own folder and the old `slug` value together (for example
  `concepts/ab-testing` next to a `slug` of `ab-testing`) counts as a
  match, since the shorter value is fully contained inside the longer one
  — nothing is lost by keeping the longer `id` and dropping the duplicate
  `slug`. This only happens when the replacement field is present, holds a
  valid value, and matches the old one this way; if the two genuinely
  disagree, both are left in place and the warning keeps showing, because
  that mismatch needs a person to look at it, not an automatic guess.
- The notice shown after an upgrade now separates what will be repaired
  automatically from what still needs a person's judgment, and only names
  the commands that actually apply to what was found — instead of always
  suggesting the same two commands regardless of what is wrong.
- `/lumi-ingest` now checks its own new and updated pages before marking an
  entry done, instead of trusting that the step succeeded.
  `/lumi-migrate-legacy` now also picks up the specific findings the
  automatic repair leaves standing (an ambiguous link, a rating with no
  safe default), not only the fields a Lumina version explicitly renamed.

### Fixed

- The update check compared versions by their numeric core only, so anyone
  running a pre-release build was never told about the stable release it led
  to: `1.12.0-next.0` and `1.12.0` looked identical to it. Version comparison
  now follows semver precedence — stable outranks its own pre-releases,
  numeric identifiers compare numerically, and build metadata is ignored.
- Six page templates (source, concept, person, summary, topic, foundation)
  had drifted out of step with the wiki's own rules: each one was missing
  required frontmatter fields (`id`, `created`, `updated`) and instead
  carried two fields that were never part of the rules at all (`slug`,
  `date_added`). Every page written from these templates started life
  incomplete, without anyone noticing until lint caught it.
- Once a page was incomplete, `lint.mjs --fix` used to patch every kind of
  missing field with the placeholder word `TODO` — that satisfied the
  "something is there" check but permanently failed the "is it the right
  kind of value" check, since `TODO` is never a valid date or number. Once a
  page reached this state, nothing could repair it automatically, and the
  notice shown after an upgrade recommended a command that could not help
  either. `--fix` no longer writes `TODO` under any circumstances.
- A page whose `id`, `type`, or `title` still carried that same `TODO`
  placeholder from an older run of the repair above was invisible to every
  check — a placeholder word looks exactly like ordinary text, so nothing
  ever flagged it. Lint now treats `TODO` as never a real value, for any
  field the wiki tracks, and reports it; `--fix` recovers the real value
  the same way it already does for a genuinely missing field — from an
  older field name, from the page's file path, or from its own heading —
  wherever that recovery is possible, and, if recovering `id` this way
  also means an old `slug` field is now a confirmed duplicate, that old
  field is cleared out in the same pass.
- `wiki.mjs set-meta` used to save whatever value it was given, even one
  that plainly didn't match what the field expects (text where a date
  belongs, for example). It now checks the value against the field's
  expected type first and refuses to save one that doesn't fit.
- The page check also stopped skipping one kind of field, so a page that
  was reported as fine before may now be reported as needing attention.
  Nothing on the page changed — the problem was always there and simply
  wasn't being looked at.
- A repaired link is now reported as repaired even when the same link
  appears more than once on a page. Before, only the first one counted,
  so a page that had been fully fixed could still be listed as needing
  work, and the check could end with a failure notice after a successful
  repair.
- Example links written inside a code block are now left alone. They are
  illustrations of how to write a link, not links, so they are no longer
  reported as broken and no longer rewritten.
- A link pointing at a page whose file name was about to be tidied up is no
  longer touched twice in the same pass. Previously the two repairs worked
  against each other and could leave the link pointing at a page that no
  longer existed, with no way to recover it afterwards.
- A value that is clearly wrong for its field, such as a year typed where a
  list of authors belongs, is now kept and reported instead of being
  replaced with an empty list. Nothing you wrote is thrown away just
  because the repair could not interpret it.
- Repairs are now checked before they are saved: if the repaired value would
  not read back exactly as intended, it is not written at all and is
  reported for you to decide instead. This stops a repair from quietly
  changing a title that contains quotation marks, or from writing one that
  the next check would reject forever.
- Notes filed under a parent, such as reading notes belonging to a book, keep
  the parent in their identifier. An older field naming only the short form
  is no longer trusted over the file's own location, and is no longer
  removed when the two disagree.
- Links that already name a section of the wiki, and links that are actually
  web addresses, are no longer redirected to a similarly named page in a
  different section. They are reported with a note naming the near match so
  you can decide.
- Links relating to pages recorded in the connection map are only filled in
  when the page still exists, and a page is never linked to itself.
- A page's title is no longer taken from a comment inside a code block, or
  from the paragraph after an empty heading.
- Padded links and links written with a `.md` ending are now repaired rather
  than reported as repairable and then skipped on every run.
- A problem the repair could not actually resolve is no longer still labelled
  repairable afterwards. This is what previously caused the follow-up steps
  to skip real work, and left the advice option silent about it.
- Asking for advice alone now reports advice for everything the repair could
  not handle, without changing any file.
- An optional field can be cleared again, and a rejected value now says how
  to supply it as written text.
- Saving an entry no longer stalls when the automatic repair had already
  cleaned up every problem it found. The step deciding whether an entry is
  finished was still counting problems that had just been repaired, so a
  clean entry could be left marked unfinished and you would be asked to
  resolve something that was no longer wrong. The same miscount affected
  editing a page and three of the research steps, and is fixed in all of
  them.
- The command that changes a single field now refuses the placeholder word
  `TODO`, the same way the page check already rejects it. This was the last
  remaining way to write that placeholder back into a page and recreate the
  exact problem the rest of this release removes. The refusal message says
  to supply a real value rather than suggesting a way of quoting it, which
  could not have helped here.
- The notice shown after an upgrade works again on wikis larger than a few
  dozen pages. Its reading of the wiki was being cut short partway through
  with no sign that anything had gone wrong, so on most real wikis the
  notice simply never appeared at all. It also now confirms which problems
  the automatic repair can genuinely resolve before recommending it, rather
  than trusting an early guess, so it no longer points you at a repair that
  would decline the work.

### Migration

- If your wiki was created or upgraded before this release, some pages may
  already carry the `TODO` placeholder — in a date or number field, or in a
  page's own `id`, `type`, or `title` — left behind by an older, less
  careful repair. Run `node _lumina/scripts/lint.mjs --fix` (or ask your AI
  agent to run `/lumi-check`) to clean up everything that can be recovered
  safely — empty lists, dates, page ids, types, and titles are handled
  automatically, and lists such as key sources or related concepts are
  rebuilt from your wiki's existing links. A small number of fields, such
  as a publication year or an importance rating, cannot be safely guessed
  and will still be reported afterward — run
  `node _lumina/scripts/lint.mjs --suggest` or `/lumi-migrate-legacy` to see
  exactly what each one needs. Expect to make the final call yourself on
  those; that is expected, not a sign anything went wrong.
- The same repair also clears out older, duplicate field names left behind
  by earlier upgrades (an old `slug` once `id` is set — including when
  `id` also names its own folder — an old `date_added` once `created` is
  set, and so on), so the number of warnings you see after running it
  should drop sharply on a long-lived wiki, often to a small handful.
  Anything still reported after that run is a genuine disagreement between
  an old field and its replacement, not something the tool missed — it
  needs you to decide which value is right, and that decision is the point,
  not a sign anything went wrong.

## [1.10.1] - 2026-07-26

### Changed

- Reorganized the README and user guides in English, Vietnamese, and Simplified
  Chinese around clearer beginner, research, command-reference, and advanced
  paths. The beginner guides now start with `/lumi-help`; the Vietnamese guide
  also links to the Lumina-Wiki video walkthrough.
- Packaged the watchlist schema, scheduler patterns, and runner guidance with
  the scheduled-discovery skills themselves, so installed skills do not depend
  on repository documentation that may be absent or on a different version.

### Fixed

- Scheduled-discovery guidance no longer uses a feed dry-run immediately before
  a real run, which could otherwise mark feed entries as seen before candidates
  are recorded.
- Synchronized the package lockfile version with the published package version.

## [1.10.0] - 2026-07-26

### Added

- Multi-wiki knowledge-assistant mode: a global wiki registry (name, aliases,
  path, description, packs) at `~/.lumina/wikis.json`, managed through the new
  `lumina wikis add|remove|list|resolve|doctor` commands so one chat assistant
  can look after several wikis without ambient reliance on the current
  directory.
- `--agents openclaw|hermes` install option: places the `lumi-*` skill set,
  including the new `lumi-hub` fleet-management skill, into the target
  platform's global skills directory so an always-on assistant (OpenClaw,
  Hermes) can route requests to the right wiki. This target writes no
  workspace payload (`_lumina/`, `wiki/`, entry-point stubs) — only skills.
- Non-destructive skill install, made real: Lumina now checks what is
  actually sitting at each of its skill locations before touching it,
  instead of trusting its own installation record that something there is
  safe to replace. If the content doesn't match what Lumina itself put
  there — a folder, a linked shortcut, or a plain file — it is left alone
  with a warning, never deleted or overwritten. This protection applies
  every time Lumina writes skills, not just the first time: on a fresh
  install, a later reinstall or upgrade, removing an optional pack, or
  switching which AI tool a wiki targets. It covers a project's own skills
  folder as well as OpenClaw's and Hermes's shared global skills folder. If
  removing an old entry ever fails partway through (a locked file, a
  permissions problem), Lumina reports it and keeps going instead of
  aborting the whole install or uninstall over one stuck file.
- `lumina wikis doctor [name] [--fix]`: a structure and lint health check for
  one or every registered wiki, with an additive-only repair mode that only
  ever creates missing pieces — it never rewrites or deletes existing content.
- `lumina wikis inspect <path> [--packs <list>] --json`: a read-only,
  zero-side-effect classification of any path — `missing`, `empty`,
  `unmanaged` (has files, but none of them are a Lumina wiki), `wiki-partial`,
  or `wiki-ok` — plus existing file counts/samples and an `asks` list of what
  still needs collecting before registering it. First step of the new
  chat-driven "inspect → ask the user → register" wiki-onboarding flow, owned
  end to end by the `lumi-hub` skill.
- `lumina wikis add <path> --provision --yes [--name ...] [--alias ...]
  [--description ...] [--packs ...]`: creates a new wiki at `<path>` (using a
  lightweight setup — just the wiki itself: `README.md`, `_lumina/`, `wiki/`,
  `raw/`, `graph/`; no per-project skill copies, no IDE entry-point files,
  since the skills already live globally; recorded on the wiki as
  `profile: "minimal"` so it's never mistaken for an incomplete regular
  install) and registers it in one step; or, if `<path>` already contains a
  valid wiki, registers it in place without installing or upgrading
  anything, reporting a `versionSkew` when the wiki's own engine version
  differs from the running one. Additive-only in both cases — nothing
  pre-existing is ever overwritten. `--provision` without `--yes` exits 2 on
  purpose, so an agent can never write files without the user having agreed
  in chat first.
- `lumina wikis add --provision` now handles repeats and mix-ups safely.
  Running the exact same registration a second time (same name, same
  folder) — which a chat assistant does routinely after a dropped
  connection or a repeated message — succeeds quietly instead of returning
  an error. Trying to register the same folder a second time under a
  different name is rejected, so one wiki can never end up listed twice
  under two different names. Both checks recognize the folder correctly
  even when it's reached through a different letter case, a shortcut/
  symlink, or a mounted drive pointing at the same place.

### Fixed

- `lumina install --agents openclaw|hermes` now does exactly what the docs
  promise: a global, skills-only install. Previously it also scaffolded a
  full wiki project (`README.md`, `wiki/`, `raw/`, `_lumina/`, …) into
  whatever directory you happened to run it from, so running the documented
  command from your home directory would scatter project files there. The
  directory you run it from is now left completely untouched.
- `lumina wikis resolve` no longer reports success for a wiki whose folder
  has been deleted, moved, or replaced since it was registered. It used to
  return the last-known path as if everything were fine, which could send
  an assistant to work inside a folder that is no longer a wiki. It now
  fails clearly (exit 2), includes the last-known path and the reason, and
  suggests `lumina wikis doctor` or re-registering if the wiki moved.
- Registering a wiki whose name is written entirely in a script without
  Latin letters (for example Chinese, Cyrillic, or Japanese) used to be
  silently filed under an empty identifier, which made a second such wiki
  impossible to add and could route lookups to the wrong wiki. Such names
  (and aliases) are now rejected up front with a clear message asking for
  a `--name` or `--alias` containing Latin characters — Vietnamese with
  diacritics works fine and is unaffected.
- `lumina uninstall` no longer deletes an entry-point file (`CLAUDE.md`,
  `AGENTS.md`, `GEMINI.md`, etc.) if you've edited it since Lumina wrote it —
  it's checked and preserved instead, the same protection re-running the
  installer with an AI tool removed already had. This bug has existed since
  entry-point files were introduced: uninstalling always deleted them
  outright, silently taking any of your own notes in them with it.
- `/lumi-migrate-legacy` — a core skill that has shipped since v0.7.0 — was
  missing from the catalog `/lumi-help skills` reads, so it never showed up
  in that list even though the skill itself always worked when called by
  name. It is now listed like every other skill.

### CI

- The skill-catalog integrity check (`npm run test:catalog`, shipped since
  v1.4.0) now actually runs in CI and as part of `npm run test:all`. It had
  never been wired into either, so a catalog problem like the one above
  could ship without any automated test catching it.

## [1.9.2] - 2026-07-18

### Added

- `wiki.mjs remove-citation <from> <to> [--dry-run]` — idempotently removes
  the matching forward `cites` record from `wiki/graph/citations.jsonl`,
  mirroring `add-citation`. Idempotent when the citation is absent
  (`removed: 0`) and supports `--dry-run`. Citations store no reverse
  record (`cited_by` is derived at read time), so only the single forward
  record is removed.

### Changed

- Reworded the `remove-edge` and `replace-edge` citation guard messages to
  point at the correct `add-citation` / `remove-citation` commands.

## [1.9.1] - 2026-07-18

### Added

- `wiki.mjs remove-edge <from> <type> <to> [--dry-run]` — idempotently removes
  a single relationship from `wiki/graph/edges.jsonl`, including its reverse
  edge (respecting the terminal/exempt/symmetric gate). Matches regardless of
  stored confidence; no-op (exit 0) if the edge is already absent; rejects
  `cites`/`cited_by` and unknown edge types (exit 2). Emits a best-effort
  `advisories` warning when a page body still contains the corresponding
  `[[wikilink]]` after removal, since page bodies do not encode relation type
  and are not auto-edited.
- `wiki.mjs replace-edge <from> <old-type> <to> <new-type> [--confidence high|medium|low] [--dry-run]`
  — corrects a relationship's type as a single convergent write (remove old +
  add new, both directions), preserving the old edge's confidence unless
  overridden. Lets an ingest mistake like recording `introduces_concept` when
  the source only `uses_concept` be fixed without any page edit, since bodies
  list concepts in a type-agnostic `## Concepts` section.
- Lint check L17: flags any edge in `edges.jsonl` whose `from` or `to`
  endpoint is an internal slug that does not resolve to an existing wiki file
  (URL endpoints are skipped), catching edges left pointing at deleted or
  renamed entities.

## [1.9.0] - 2026-07-16

### Added

- Long-source ingest pipeline: `/lumi-ingest` now detects 50+ page / ~50k+
  token sources (whole books, theses) and switches to a multi-pass reading
  workflow (`references/long-source.md`) — structure map first, then one
  page-anchored reading note per chapter/part under
  `wiki/readings/<source-slug>/`, then a source page synthesized from the
  notes instead of a single-pass summary. Resumable per unit via the
  existing ingest checkpoint.
- New core page type `readings` (Reading note) with `annotates`/`annotated_by`
  edge pair linking notes to their source page. Reading notes are exempt
  from the `wiki/index.md` catalog (like `reflections/`); the source page is
  their entry point.
- New core tool `_lumina/tools/verify_quotes.py` — mechanically checks
  page-cited quotes (`(p. N)`, `(pp. A-B)`, `(tr. N)`) in reading notes and
  source pages against the source PDF (OK / NEAR / FAIL verdicts, JSON
  output). Wired into ingest step-03 as a pre-check before grounding
  verification.
- `extract_pdf.py` gains `--markers` (emit `[[page N]]` page markers with
  absolute page numbers) and `--info` (JSON page/char/token size summary).

### Changed

- `/lumi-reading-chapter-ingest` and `/lumi-ingest` now route between each
  other: a finished book ingested whole goes to `/lumi-ingest`; a novel the
  user is still reading stays chapter-by-chapter so plot recaps remain
  spoiler-safe.

## [1.8.0] - 2026-07-07

### Added

- `npx lumina-wiki install` run again over an existing installation now
  offers a "Quick update" vs "Modify installation" menu (interactive
  terminals only, skipped when `--yes` or `--packs`/`--ide-targets`/`--lang`
  are passed). Quick update keeps the current configuration exactly as
  before; Modify installation re-runs the pack, IDE-target, and language
  prompts prefilled with the current config, without re-asking for the
  install directory or research purpose.
- After every install/upgrade, if packs exist that aren't installed yet
  (e.g. one added in a newer release), a one-line hint now points at
  "Modify installation" so they stay discoverable instead of silently
  skipped on `--yes`/headless upgrades.

### Fixed

- The interactive locale-switch confirmation during install prompts didn't
  propagate the user's confirmation, so the `LOCALE_SWITCH_REFUSED` safety
  gate could incorrectly abort an upgrade the user had just approved.

## [1.7.3] - 2026-07-05

### Fixed

- `/lumi-ask` was missing `Write` in `allowed-tools`, so Step 6 ("file the
  answer as an output page") could not actually create the page.
- `/lumi-ask` Step 6 filed a new `outputs/`/`summary/` page without adding it
  to `wiki/index.md`, leaving a stale-index warning (L09) after every filed
  answer.
- `/lumi-ask` subgraph traversal (Step 3) could silently miss half of a
  symmetric edge (`related_to`/`same_problem_as`/`appears_with`): these are
  stored once with sorted endpoints, so a page whose slug sorts later only
  ever saw the edge under `inbound`, never `outbound`.

### Added

- `/lumi-ask` now lists the matching `raw/sources/` filenames (names only,
  contents unread) when a question can't be answered from the wiki, so the
  user can open them directly instead of only being pointed at
  `/lumi-ingest`.
- `/lumi-ask` confidence calibration now reads each cited page's
  `confidence` and `verify_status` frontmatter and downgrades or flags the
  answer when a source is `low`/`unverified` confidence or has
  `findings_pending`/`drift_detected` verify status, suggesting
  `/lumi-verify <slug>`.

## [1.7.2] - 2026-07-05

### Fixed

- `/lumi-ingest` step-03-verify referenced `src/skills/core/verify/` — the
  repo source tree — instead of the installed workspace path. On any
  non-Claude-Code IDE target (Codex, Gemini, Cursor, generic), the file
  never existed post-install, so grounding verification silently had
  nothing to follow. Fixed all three references to
  `.agents/skills/lumi-verify/`, which the installer copies unconditionally
  for every IDE target.
- Added an `ingest_status` handler for the `not_applicable` verify verdict,
  which was previously unhandled during ingest.

### Added

- `/lumi-ingest` now checks external identifiers (DOI/arxiv/S2) for an
  existing source page before generating a slug, so the same paper
  ingested under a different title no longer creates a duplicate page.
- Concept stub creation now scans existing concepts for acronym/expansion
  and singular/plural variants before creating a new one.
- Key Claims in drafted source pages now require a source locator
  (section/page/heading), so the grounding reviewer in step-03 no longer
  has to re-scan the whole raw file to check a claim.
- A concept-count rubric (roughly 3-7 per source) to keep the graph from
  being diluted by over-extracted keyword stubs.
- PDF preprocessing now runs before type detection in step-01, so runtimes
  without native PDF reading don't fail attempting to read the raw binary.

## [1.7.1] - 2026-07-02

### Added

- `wiki.mjs init --pack learning` now creates `wiki/reflections/`, matching the
  learning pack's entity schema. Valid `--pack` values are derived from the
  schema instead of hardcoded, so future packs stay in sync automatically.

### Fixed

- `/lumi-research-topic` previously failed every `add-edge` call with "Unknown
  edge type" because the topic-organization edges it relies on
  (`includes_source`/`included_in_topic`, `covers_concept`/`covered_by_topic`)
  were missing from the schema. Added all four to `EDGE_TYPES`.
- Corrected skill-prompt and documentation drift: the reset skill's dry-run
  output format, the internal lint-check reference table (was missing
  L10-L12), and the documented behavior of ingest phase checkpoints (keyed
  by file basename, not slug, since the checkpoint exists before slug
  generation; the checkpoint JSON's `slug` field, written once the slug
  phase completes, is now documented as the way other skills match a
  checkpoint to its wiki entry).

## [1.7.0] - 2026-06-16

### Added

- **Advanced paper ranking** via the new research-pack skill
  `/lumi-research-rank`. It scores an already-ingested paper and records the
  results on its source page, both as a machine-readable `ranking:` frontmatter
  block and a human-readable `## Ranking` scorecard. Re-running refreshes the
  ranking and preserves any notes inside `<!-- user-edited -->` markers.
- **Citation influence signal**: surfaces Semantic Scholar's influential-citation
  count alongside the raw citation count (reuses the existing `fetch_s2.py`; no
  new key required).
- **4C qualitative rubric** (Correctness, Clarity, Contribution, Context, each
  scored 1-5) produced with a three-pass reading method to keep the assessment
  efficient. Scores are explicitly recorded as LLM-assessed with a timestamp.
- **Venue prestige** recorded from the agent's own knowledge and explicitly
  flagged as an estimate (`venue_source: llm-estimated`) — no live API or
  bundled dataset.
- **Optional, key-gated influence fetchers** `fetch_scite.py` (Scite.ai Smart
  Citation tallies) and `fetch_altmetric.py` (Altmetric attention score). Both
  degrade gracefully: with no key set they exit with a clear message and the
  skill simply skips that signal. New `.env` keys `SCITE_API_KEY` and
  `ALTMETRIC_API_KEY`.

### Changed

- Source page schema gains an optional `ranking` frontmatter object (no change
  required for existing un-ranked pages).

## [1.6.2] - 2026-06-15

### Fixed

- Repaired stale Claude skill links during upgrades by validating their real
  targets instead of trusting the previously recorded link strategy.
- Made POSIX skill links relative so copied, moved, or renamed workspaces can
  be upgraded without retaining links to their old absolute location.
- Reconciled removed packs and IDE targets by deleting obsolete
  installer-managed skills, tools, links, and unchanged generated stubs while
  preserving modified or user-owned files.
- Made `npx lumina-wiki install` detect and upgrade an enclosing workspace when
  invoked from a nested directory, while explicit `--directory` and `--cwd`
  targets remain exact.
- Fixed interactive locale switching for existing and legacy workspaces,
  including default-language cascading and confirmation binding to the final
  resolved locale.
- Made installation fail clearly when required Claude skill links cannot be
  created instead of writing successful state for a partial install.

## [1.6.1] - 2026-05-18

### Fixed

- Restored v1.6 research tool scripts to the npm package allowlist so
  upgrades include OpenAlex, Unpaywall, CORE, RSS, and PDF resolution tools
  (fixes #20).
- Expanded the package-readiness check (`scripts/ci-package.mjs`) to require
  every Python tool copied by the installer, preventing future research-pack
  tarball omissions.

### Changed

- OpenAlex research tooling now authenticates via `OPENALEX_API_KEY` /
  `api_key` query parameter instead of the deprecated `OPENALEX_MAILTO`
  polite-pool flow. The new key enables OpenAlex's free daily API budget and
  usage tracking. Existing users should rename `OPENALEX_MAILTO` to
  `OPENALEX_API_KEY` in their local `.env` — the old variable is ignored.
- `fetch_openalex.py` search `per_page` is now clamped to 100 (the OpenAlex
  documented maximum) and explicit 401/403 handling surfaces a clear error
  message when the key is rejected.

### CI

- Dropped Node 22 from the test matrix across all OSes due to an upstream
  `node:test` IPC bug (`ERR_TEST_FAILURE` / structured-clone deserialization)
  that surfaced intermittently on Windows, macOS, and Linux runners.
- Cold-start budget gate now runs only on `ubuntu-latest`; Windows and macOS
  hosted runners have filesystem latency that makes the 350 ms threshold
  infeasible regardless of code changes.
- `Node 20 / windows-latest` marked `continue-on-error: true` to surface a
  remaining Windows-only `node:test` flake as a warning instead of blocking
  the build (tracked in #23).

## [1.6.0] - 2026-05-15

### Added — Multi-provider PDF resolution + RSS / Atom feeds (research pack)

- **OpenAlex fetcher** activated as the metadata anchor across the new ladder
  (Phase 1–2). `external_ids.openalex` namespace now persists Work IDs
  (`^W\d+$`).
- **`fetch_unpaywall.py`** — DOI → best OA PDF URL. Requires
  `UNPAYWALL_EMAIL` (free email-of-record).
- **`fetch_core.py`** — CORE search + download-url. Optional
  `CORE_API_KEY`; ladder skips CORE on 429 and warns once.
- **`resolve_pdf.py`** — 2-layer orchestrator. Layer A always runs OpenAlex
  (cross-walks DOI ↔ arXiv ↔ OpenAlex). Layer B is a stop-on-first-200 PDF
  ladder: `oa_url → unpaywall → core → arxiv`. Each provider attempt is
  logged to stderr; the final shape carries `external_ids`, `sources[]`,
  `pdf_path`, and `status` (`ok` | `metadata_only` | `failed`).
- **`fetch_rss.py`** — RSS / Atom poller with etag caching, defusedxml-based
  XXE rejection, per-feed state files under `_lumina/_state/feeds/<id>.json`,
  spill-aware `max_new` cap, and 5000-entry / 90-day `last_seen_guids`
  eviction.
- **Watchlist `type: feed`** items extend `_lumina/config/watchlist.yml`
  additively. v1 files without `type` keep validating (defaults to
  `topic`). Feed URLs are gated to `^https://` and rejected if they start
  with `--` (flag-injection defense-in-depth).
- **`/lumi-research-watch-run`** skill orchestrates a single pass over the
  consolidated watchlist (topics + feeds). User owns scheduling — three
  patterns documented (cron, launchd, Task Scheduler).
- **`cron-daily.sh` wrapper** ships under
  `_lumina/scripts/scheduler-samples/`. Inert until the user wires it into
  their scheduler. Sets `umask 077`, `chmod 600` on the log,
  rotates at 1 MB.
- **`extract_ids_from_text()`** in `id_utils.py` — reusable free-text
  identifier harvester for feed entry titles / summaries / link hrefs.

### Added — Project governance

- `CONTRIBUTING.md` at the repo root: workflow checklists for adding skills,
  fetchers, schema changes, installer changes, and entry-point stubs; the
  trilingual user-docs convention; CI gates; exit-code contract; and a section
  specifically scoped to AI-agent contributors that points at
  `docs/project-context.md`, `CLAUDE.md`, and `docs/DEVELOPMENT.md` as
  load-bearing context.
- `CODE_OF_CONDUCT.md` at the repo root: Contributor Covenant v2.1, contact
  `tronghieu.luu@gmail.com`. Linked from `CONTRIBUTING.md` §2.
- `SECURITY.md` at the repo root: supported-versions table, private
  reporting channels (GitHub Private Vulnerability Reporting + email),
  in-scope / out-of-scope surfaces, severity bands, and coordinated
  disclosure expectations.
- `.github/PULL_REQUEST_TEMPLATE.md`: per-change-type checklists that
  mirror `CONTRIBUTING.md` §5 (skill / fetcher / schema / installer),
  trilingual docs checkpoint, and a rule-deviation prompt.

### Security

- **SSRF guard** (`_safe_url`) on every PDF candidate URL: rejects RFC1918,
  loopback, link-local, multicast, cloud-metadata (169.254.169.254).
  Re-validated post-redirect.
- **`fetch_pdf.py` mid-stream size cap** (`MAX_PDF_BYTES = 100 MiB`) — a
  malicious endpoint that lies about Content-Length now aborts mid-download
  and cleans up `.tmp`.
- **DOI filename hashing** — DOIs are hashed to a 16-char SHA-256 prefix on
  disk to neutralize Windows-reserved-name collisions (CON, PRN, AUX, NUL).
- **XXE pre-parse** — every RSS / Atom body is run through
  `defusedxml.ElementTree.fromstring` before feedparser sees it; DOCTYPE /
  billion-laughs payloads are rejected without state mutation.

### Requirements

- New optional env vars: `UNPAYWALL_EMAIL`, `CORE_API_KEY`. Both gracefully
  skip (ladder continues) when unset.
- `requirements.txt` adds `feedparser>=6.0` (research pack only).

### Backwards compatibility

- `external_ids.openalex` is additive — existing pages continue to validate.
- `sources[]` is additive — entries without an entry stay valid.
  `ns/value` fields drop silently if either is missing or invalid (same
  forgiveness model as the existing `url` field).
- Watchlist v1 (no `type` field) still validates and runs unchanged.
- `fetch_pdf.py` CLI is stable; new helpers (`_safe_url`, `head_check`,
  `MAX_PDF_BYTES`) are additions only.

## [1.5.0] - 2026-05-10

### Added — Learning Pack: `/lumi-learning-reflect` self-reflection skill (PRs #16, #17)

- New optional **learning** pack installable via `npx lumina-wiki install --packs core,learning`.
- New skill `/lumi-learning-reflect`: guides metacognitive self-reflection sessions on any concept or source in the wiki.
  - Creates or updates `wiki/reflections/<slug>.md` — a personal reflection page with a rewritable **"Current understanding"** section and an append-only **"Evolution"** log.
  - AI acts as a metacognitive mirror: reads past entries, quotes the user's own words, and asks prompting questions — but **never writes reflection content**. The user always authors their own understanding.
  - Reflection pages are a personal overlay exempt from bidirectional-link requirements (`reflections/**` added to exempt globs in `schemas.mjs`).
- `schemas.mjs` gains the `reflections` entity type (7 required frontmatter fields: `id`, `title`, `type`, `created`, `updated`, `related_concepts`, `related_sources`, `evolution_count`) scoped to the learning pack.
- `commands.js` registers the learning pack as a valid selectable option (`VALID_PACKS`), creates `wiki/reflections/` on install, and wires up the `/lumi-learning-reflect` skill symlink.
- Template READMEs (EN/VI/ZH) and `lumi-help.csv` catalog updated to include the new skill and Learning Pack install option.
- `cross-reference-packs.md` and `page-templates.md` schema docs extended with reflection page format.
- PR #17 follow-up: locale strings (EN/VI/ZH) for the new pack prompt, `prompts.js` pack description, and `assert.rejects` CI fix.

## [1.4.0] - 2026-05-09

### Added — `/lumi-help` orientation skill (PR #9)

- New core skill `/lumi-help` with three modes:
  - **Mode A — Orientation** (default): reads live workspace state
    (`manifest.json`, `wiki/index.md`, `wiki/log.md`, `raw/`) and recommends
    a single next action. Stale-log surfaces as a 30-day idle hint after
    the primary recommendation, not as the primary action itself.
  - **Mode B — Catalog** (`/lumi-help skills` or `/lumi-help catalog`): parses
    `_lumina/schema/lumi-help.csv` and renders the full skill list grouped by
    pack. Only sections matching installed packs are rendered at install time.
  - **Mode C — Framework Q&A** (`/lumi-help explain <question>`): answers
    how-it-works questions by citing shipped schema docs (`README.md` schema
    block, `page-templates.md`, `cross-reference-packs.md`, `graph-packs.md`,
    and the relevant `SKILL.md`).
- `src/templates/_lumina/schema/lumi-help.csv` — pack-conditional skill
  catalog (CSV, `{{#if pack_*}}` gates rendered at install time). Single
  source of truth for skill names, menu strings, and prerequisite ordering.
- `src/templates/_lumina/schema/lumi-help-runbook.md` — procedural detail
  (bash probes, decision ladder, output formats) separated from the SKILL.md
  contract; loaded on demand.
- `cleanupObsoleteCatalog()` in `manifest.js` removes the pre-v1.4
  `skills-catalog.md` and `_state/skills-manifest.json` on re-install —
  best-effort, `ENOENT` is not an error.
- `scripts/verify-lumi-help.test.mjs` — integrity test: validates CSV header
  contract, column counts, id/menu uniqueness, valid enum values, pack gating,
  and cross-references for all four pack combinations.
- `test:catalog` script wired into `package.json` (`node --test scripts/verify-lumi-help.test.mjs`).
- User guides (EN/VI/ZH) gain a `/lumi-help` section and a "Meet /lumi-help"
  opener in Quick Start.

### Fixed

- `--cwd` / `--directory` flag propagation regression: dropping the
  program-level `process.cwd()` default unmasks user-supplied `--cwd` values
  that were being short-circuited by commander's `??` chain. Pinned by new
  tests in `bin/lumina.deprecations.test.js`.

## [1.3.0] - 2026-05-09

### Added — Local text-document ingestion (research pack)

- `prepare_source.py` (research pack tool) now supports `.docx`, `.rtf`, and
  `.epub` in addition to the existing PDF / TeX / HTML / Markdown formats.
- Hardened against zip-bomb (raw size cap + decompressed total cap) and XXE
  / XML billion-laughs (`defusedxml.defuse_stdlib()`) for ZIP-of-XML formats
  (`.docx`, `.epub`).
- DRM-protected EPUB detection: explicit error with hint instead of an
  opaque parse crash. Lumina does not strip DRM.

### Requirements

- The new format support requires the **research pack**:
  `lumina install --packs core,research`. After install run
  `pip install -r _lumina/tools/requirements.txt` to fetch
  `python-docx`, `striprtf`, `ebooklib`, `beautifulsoup4`, and `defusedxml`.
- Missing libs raise an actionable `ValueError` (CLI exit 2) with the
  `pip install …` hint — no silent empty-text writes.

### Known Limitations

- `.docx`: shapes, text boxes, headers/footers, table cells not extracted.
- `.rtf`: table layout and embedded images discarded.
- `.epub`: images, CSS, footnotes, and cross-references discarded; chapter-
  level segmentation is **not** emitted in v1 — it will land alongside
  `/lumi-chapter-ingest` EPUB support in a future release.
- `.odt`, image (`.png`, `.jpg`) and scanned-PDF ingestion remain out of
  scope. See the roadmap entry "Vision/OCR ingestion" for the follow-up.

## [1.2.0] - 2026-05-07

### Added

- **Multilingual installer (PR #7).** Interactive installer prompts and
  rendered banners now ship in English, Vietnamese, and Simplified Chinese.
  Language is selected at install time and persisted; upgrades read the
  prior choice from manifest config. Localization covers prompts, summary
  output, and post-install banner — workspace template content is unchanged.
- **Persistent HTTP GET cache for fetchers (PR #5).** New
  `_lumina/tools/http_cache.py` provides a content-addressed, file-backed
  cache layer for arxiv / DOI / Semantic Scholar / web GET requests, shared
  across `discover` and `ingest` runs. TTL is configurable via env
  (validated at load time) and a cache schema version pins the on-disk
  format so future shape changes self-invalidate. List-of-tuples query
  params bypass caching by design.
- **Bun smoke job in CI (PR #3).** GitHub Actions now runs a Bun
  compatibility job alongside Node, catching runtime divergences early
  (path resolution, module loading, child-process spawn) without making
  Bun a supported runtime contract.
- **Claude Code GitHub Actions workflows (PR #8).** Two opt-in workflows —
  Claude PR Assistant (mention-triggered) and Claude Code Review (auto on
  PR open/sync) — are shipped under `.github/workflows/`. Both are
  restricted to repository maintainers on this public repo to prevent
  unsolicited token usage from forks.
- Source pages gain an optional `external_ids` frontmatter object holding
  validated cross-source identifiers across four namespaces: `doi`, `arxiv`,
  `s2`, and `url` (canonical form). The namespace registry is locked to
  these four — `openalex`, `isbn`, and `s2_corpus` are reserved but not yet
  implemented.
- New module `_lumina/scripts/external-ids.mjs` and its Python mirror
  `_lumina/tools/id_utils.py` provide pure helpers (`normalizeExternalId`,
  `parseUrlToExternalIds`, `canonicalizeUrl`, `externalIdMatchKey`,
  `expandExternalIds`, `safeIdToken`, `sanitizeExternalIdsObject`). Parity is
  gated by a shared JSON fixture.
- New CLI wrapper `_lumina/scripts/parse-ids.mjs` reads a URL from `argv` and
  emits a validated `external_ids` JSON map. Skill prompts call this instead
  of inline `node -e` interpolation, eliminating shell-injection risk.
- Producers (`/lumi-ingest`, `/lumi-discover`, all fetchers) populate
  `external_ids` automatically. `init_discovery.py --exclude-keys` filters
  candidates by expanded external_ids set so a DOI excludes its arxiv form.
- Three new lint checks on source pages: **L13** (warn — namespace coverage
  derivable from `urls[]`), **L14** (error — invalid identifier value),
  **L16** (warn — `urls[]` ↔ `external_ids` mismatch). L13's remediation
  message points users at `/lumi-migrate-legacy --backfill-ids`.
- Opt-in `/lumi-migrate-legacy --backfill-ids` flag populates `external_ids`
  on legacy source pages from existing `urls[]`. Non-destructive (existing
  keys win) and idempotent. No `--dry-run` — review with `git diff`.
- Source pages gain an optional `sources` frontmatter array recording fetch
  provenance: `[{provider, fetched_at, url?}]`. Each ingest run appends one
  entry — multi-fetch keeps history rather than replacing.
- New CLI wrapper `_lumina/scripts/build-source.mjs` (and the underlying
  `buildSourceEntry` / `build_source_entry` helpers in `external-ids.mjs` /
  `id_utils.py`) constructs one validated entry per fetcher run. Provider
  must be a kebab/snake slug (max 32 chars). `/lumi-ingest` Phase 3 calls
  it after writing `external_ids`.

### Changed

- `init_discovery.py` flag renamed in place: `--exclude-ids` →
  `--exclude-keys`. No deprecation alias (LLM-driven, no human contract).
- `wiki.mjs` `parseFrontmatter` / `stringifyFrontmatter` now round-trip
  top-level YAML object values (block-mapping form). `set-meta external_ids`
  runs `sanitizeExternalIdsObject` automatically — `__proto__` and unknown
  namespaces are stripped before persisting.
- `EXTERNAL_ID_NAMESPACES` source of truth moved from `external-ids.mjs` to
  `schemas.mjs` (where pure-data lives). `external-ids.mjs` now imports and
  re-exports it for back-compat with downstream consumers.

### Migration

- Legacy wikis with no `external_ids` populated will see L13 warnings on
  source pages whose `urls[]` contain an arxiv/doi/s2 URL. Run
  `/lumi-migrate-legacy --backfill-ids` to populate them. The standard
  migration flow (`/lumi-migrate-legacy` without the flag) is unchanged.

## [1.1.0] - 2026-05-06

### Added

- `/lumi-research-topic` skill (research pack) — cluster existing concepts and sources into a thematic topic page under `wiki/topics/`. AI proposes the cluster from the graph; you confirm before anything is written.

### Changed

- READMEs (en/vi/zh) and section titles drop the `(v0.1)` qualifier; skill count badge is now `Skills-Many` so it does not need bumping per release.
- User guides (en/vi/zh) align the `/lumi-ingest` "What you get back" section across languages.

## [1.0.0] - 2026-05-06

### Added

- `lumina discover run` command for one-shot scheduled discovery runs from a workspace watchlist.
- Research-pack watchlist configuration template at install time, with upgrade behavior that preserves user edits.
- Scheduled discovery runner output under `raw/discovered/`, including scoring metadata, duplicate tracking, and run summaries.
- `/lumi-research-watchlist` skill to help users configure research watchlists with an agent.
- Advanced scheduled discovery guides in English, Vietnamese, and Simplified Chinese, covering GitHub Actions, macOS/Linux cron, and Windows Task Scheduler.

### Changed

- User guides now link to the advanced scheduled discovery guide from their guide menu.
- Scheduled discovery documentation now explains what to do after new research is found, including reviewing candidates and ingesting useful sources.
- GitHub Actions guidance now includes auto-commit behavior for discovered research output when a run finds changes.

### Fixed

- Scheduled discovery now exits non-zero when hard source fetch errors occur, so CI and cron jobs do not silently pass failed runs.
- Scheduled discovery now deduplicates the same paper across arXiv and Semantic Scholar before falling back to source-specific IDs.

### Migration

- Existing workspaces can re-run `npx lumina-wiki@latest install --yes` to receive the scheduled discovery runner, watchlist template, and watchlist skill. Existing `wiki/`, `raw/`, and user-edited watchlists are preserved.

## [0.9.1] - 2026-05-05

### Changed

- `/lumi-ingest` now uses selective human review: after the user accepts the draft, link cleanup and source checking continue automatically when clean. The skill asks again only when user judgment is needed, such as unresolved page issues, source-check findings, missing source files, overwrite/restart decisions, or saving with lower confidence.
- Installed agent context now emphasizes plain, everyday communication for non-technical users. Agents should sound like helpful knowledge assistants, use the configured communication language consistently, translate workflow terms, and avoid coding-agent language in user-facing replies.
- README-generated IDE stubs now explicitly point agents to the README's user communication rules while staying thin and regenerated.
- `/lumi-research-prefill` prompts now follow the same language rule and avoid exposing internal tool terms in user-facing choices.
- README and user guide docs in English, Vietnamese, and Simplified Chinese now describe the quieter ingest flow instead of four mandatory checkpoints.

### Fixed

- `package-lock.json` root package version is now aligned with `package.json`.

## [0.9.0] - 2026-05-05

### Added

- `/lumi-verify` — new core skill that cross-checks wiki notes against the raw sources they cite. Runs three independent reviewers (Blind structural, Grounding raw↔wiki, External web confirmation) over a single source entry or the whole wiki. Findings are written back to entry frontmatter (`verify_status`, `findings:`) and to a timestamped run report in `_lumina/_state/`. Advisory only — never edits body text. Works retroactively on any existing entry. Degrades cleanly on Bash-only runtimes (Codex, Gemini, Cursor) by writing per-reviewer prompt files and HALTing for user paste-back.
- `/lumi-ingest` rewritten as a **multi-step workflow** with four human-in-the-loop checkpoints — write the draft, check structure, cross-check claims, save. Each checkpoint pauses for review before the next phase begins. Cross-session resume: the skill reads `ingest_status` from the entry's frontmatter on entry and routes directly to the interrupted step, so a session restart never loses progress.
- Schema: `ingest_status` field (optional enum: `drafted|linted|verified|finalized`) on `sources` — coarse gate-level checkpoint state for cross-session resume. Written by `/lumi-ingest` at each gate; read on entry to route back to the interrupted step.
- Schema: `verify_status` field (optional enum: `passed|findings_pending|drift_detected|skipped|not_applicable`) on `sources` — written by `/lumi-verify` (and by `/lumi-ingest` step 3 which reuses the verify pipeline).
- Schema: `findings` field (optional array) on `sources` — structured finding records with fields `id`, `reviewer`, `class`, `claim`, `evidence`, `action`. Shape validated by `verify-frontmatter`; malformed items fail lint.
- Step files `src/skills/core/ingest/references/step-0{1-4}-*.md` — each gate lives in its own file loaded on demand; main `SKILL.md` is a thin router (≤80 lines) that reads `ingest_status` and loads the right step file.

### Changed

- `/lumi-ingest` description updated across all READMEs and user guides (EN, VI, ZH) to reflect the four-checkpoint workflow in plain language.
- `ROADMAP.md`: v0.9 section marked shipping-complete; "deferred to v0.10" placeholder removed.
- Skills table count updated to 15 (was 14) in installer and README badges to reflect the new `/lumi-verify` addition.

### Migration

- Existing source pages without `ingest_status` or `verify_status`: no action required. Both fields are optional; lint stays green.
- Entries currently mid-ingest (session interrupted before v0.9): treated as legacy on next `/lumi-ingest` call — offered lint+verify-only pass or full re-ingest.
- Custom tooling reading `schemas.mjs`: three new fields added (`ingest_status`, `verify_status`, `findings`). All additive; no removals or renames.

## [0.8.1] - 2026-05-03

### Fixed
- L02 now warns when a source page still carries the legacy `url:` (string) frontmatter field that was renamed to `urls:` (array) in v0.8. Without this, upgrades from v0.7 → v0.8 produced a clean lint result and the post-upgrade installer banner stayed silent — even though the wiki needed `/lumi-migrate-legacy` to convert the field. The legacy field is ignored at runtime, not invalid; the warning is purely a migration nudge.

## [0.8.0] - 2026-05-03

### Added
- Schema: `raw_paths` field (array, optional) on `sources` — relative paths to permanent raw artifacts backing the source page (`raw/sources/*`, `raw/notes/*`, `raw/download/<resource>/*`, `raw/discovered/<topic>/*.json`). Replaces implicit "URL is the anchor" semantic with an explicit pointer set; verify Stage A (planned v1.0) reads this directly instead of re-deriving from heuristics.
- `raw/download/<resource>/` — permanent agent-writable zone for auto-fetched full-text artifacts, partitioned by source (`arxiv`, `doi`, `s2`, `web`). Distinct from `raw/tmp/` (transient) and `raw/sources/` (human-curated).
- `_lumina/tools/fetch_pdf.py` — CLI tool: download URL to `raw/download/<resource>/<filename>`, idempotent (skip on existing, `--force` to overwrite). Resource detection from URL pattern (arxiv/doi/s2/web). Atomic write (tempfile + fsync + rename). Used by `/lumi-ingest` Mode B.
- Lint check L12: warning when `raw_paths` entries point to a missing file, escape the project root, or live in `raw/tmp/*` (transient — should be moved to `raw/sources/` or `raw/download/`).
- `/lumi-ingest` Mode B: input may be a URL, arxiv ID, DOI, or paper title from discover shortlist. Skill resolves to URL, calls `fetch_pdf.py`, ingests from the resulting `raw/download/` path. Mode A (local file path) unchanged.

### Changed
- Source frontmatter field `url: <string>` renamed to `urls: <array>` for symmetry with `raw_paths: array`. Multiple URLs supported per source (arxiv abs, DOI, repo, slides). Lint type validation expects `urls` to be an array; legacy `url` string entries flagged as unknown field. Migration handled by `/lumi-migrate-legacy` (detects and rewrites `url: <str>` → `urls: [<str>]`).
- Provenance semantic reframed raw-centric (enum unchanged, 3 values):
  - `replayable` now requires `raw_paths` non-empty with at least one entry resolving to disk (URL is no longer a precondition — file-only sources qualify).
  - `partial` requires `url` present and no resolvable `raw_paths`.
  - `missing` unchanged.
  Rubric updated in `/lumi-ingest`, `/lumi-research-discover`, `/lumi-migrate-legacy`.
- `/lumi-migrate-legacy` rubric: tier 1 reads ingest checkpoint (`_lumina/_state/ingest-<slug>.json`) for authoritative `source_path`; tier 2 falls back to slug-prefix and URL-derived-ID heuristics across `raw/sources/`, `raw/notes/`, `raw/download/**`, `raw/discovered/**`. Pages whose checkpoint points into `raw/tmp/*` are flagged for the user to relocate before backfill — skill does not auto-move human files.
- Manifest schema: `MANIFEST_SCHEMA_VERSION` 2 → 3. Migration is metadata-only (no manifest field shape change); workspace schema additions (`raw_paths`, `raw/download/`) are additive and backward-compatible — old wikis continue to lint clean (L12 warnings advisory only).
- `/lumi-migrate-legacy`: raised the work-list confirmation gate from 10 to 30 entries. Real wikis commonly have dozens of entries, and the original threshold made every migration a multi-turn chore. Lists ≤30 now proceed after the plan is reported; lists >30 still pause for explicit confirmation, since a large batch usually signals a long-dormant wiki or major schema bump worth spot-checking.

### Fixed
- `/lumi-migrate-legacy`: Step 1.2 and Step 4.1 now use `lint.mjs --summary` for counts and write `--json` to `/tmp/lumi-lint.json` before projecting findings. Avoids the Bash-tool ~30KB stdout cap which truncated full `--json` mid-string on wikis with many findings, breaking inline `JSON.parse`.

### Migration
- Existing source pages without `raw_paths`: no immediate action required. Lint stays green (`raw_paths` is optional, L12 only fires when present-but-broken).
- To backfill `raw_paths` on legacy entries, run `/lumi-migrate-legacy` after upgrading. The skill reads ingest checkpoints and applies the new tier-1/tier-2 rubric.
- If you have wiki sources currently pointing at `raw/tmp/arxiv-ingest/` or similar transient locations (a known artefact of pre-v0.8 agent improvisation): move those PDFs to `raw/download/arxiv/` (matching arxiv ID) or `raw/sources/` (custom-named), then re-run `/lumi-migrate-legacy`. Lint L12 will identify the affected pages.
- Custom tooling reading manifest: bump expected `schemaVersion` to 3 (or accept 2|3 transitionally — the manifest shape is unchanged).

## [0.7.0] - 2026-05-03

### Added
- `/lumi-migrate-legacy` core skill — LLM-driven backfill of provenance/confidence
- `CHANGELOG.md` shipped to `_lumina/CHANGELOG.md` for skill consumption
- Post-upgrade installer banner with lint summary (errors/warnings) when version bumps
- Manifest `schemaVersion` bump 1 → 2 with `legacyMigrationNeeded` flag

### Migration
- Upgrades from <0.6 set `legacyMigrationNeeded: true` in manifest. Run `/lumi-migrate-legacy` or `wiki.mjs migrate --add-defaults` to backfill `provenance` and `confidence` fields on existing sources/concepts.

---

## [0.6.0] - 2026-05-03

### Added
- Schema: `provenance` field (required enum: `replayable|partial|missing`) on source nodes
- Schema: `confidence` field (optional float 0–1) on source and concept nodes
- Lint check L11: warns when `confidence` is missing on sources/concepts
- Lint `--summary` flag outputs stable JSON shape `{ by_check: { L01..L11 } }` for machine consumption
- `wiki.mjs`: 8-hex `session_id` segment in log entries; `LUMINA_SESSION_ID` env override for multi-write correlation
- Installer `migrateManifest` helper for forward-compatible `schemaVersion` upgrades (1→1 no-op today, ready for 1→2)
- Skills: provenance/confidence rubric added to `/lumi-ingest`, `/lumi-discover`, `/lumi-prefill`
- ROADMAP: v1.0 `/lumi-verify` pass planned (3 stages: grounding A wiki↔raw, drift B raw↔URL, external C wiki↔web)

### Fixed
- CI: enumerate test files explicitly; use `fileURLToPath` for CLI path resolution
- CI: quote test globs for Windows; install `requests` for Python tests
- CI: spawn `npm.cmd` via shell on Windows
- Scripts: resolve `reset.mjs` and `wiki.mjs` paths with `fileURLToPath`
- Tools: strip Windows-illegal characters from discovery source IDs
- Docs: recommend `qmd` skill for local search across all README language files

### Migration
- Sources need `provenance` (required) added; concepts and sources may add `confidence` (optional).
- Run `wiki.mjs migrate --add-defaults` for deterministic backfill (sets `provenance: missing`, omits `confidence`), or `/lumi-migrate-legacy` (v0.7+) for LLM-driven backfill.
- `log.md` entries now include `session:<8hex>` segment — backward-compatible parser; no migration needed for existing log entries.
- `lint --summary` JSON shape is stable from this version forward; scripts consuming raw lint output should migrate to `--summary`.

---

## [0.5.0] - 2026-05-03

### Added
- Foundation aliases in wiki: named aliases for foundation nodes enable cross-skill deduplication
- `wiki.mjs resolve-alias` command for alias lookup
- Research: `/lumi-prefill` handles Wikipedia disambiguation pages and title collisions gracefully
- Research: `/lumi-discover` surfaces entry purpose field and deduplicates ingested papers; logs discovery phases

### Fixed
- `wiki.mjs resolve-alias` no-match error now unwrapped to correct stderr format

### Changed
- Policy: cross-model review framed around bundled infra, not bias — second-model review is user choice, not blocked

### Migration
- No schema changes. No migration needed.

---

## [0.4.0] - 2026-05-02

### Added
- GEMINI.md agent entry-point stub for Gemini IDE targets
- README restructured into multi-language files; skill names updated throughout
- Obsidian vault setup documented across all language READMEs; agent entry-point stubs excluded from vault
- Contributor guide added (`docs/`)

### Changed
- Skill `canonicalId` values namespaced with pack prefix (e.g. `research:lumi-discover`)
- Installer: BMAD-style directory prompt; `project_name` auto-derived from directory
- Installer: broadened Codex target; added `qwen` and `iflow` CLI targets
- Installer: yellow LUMINA WIKI banner shown on install

### Migration
- If referencing skill `canonicalId` values in custom tooling, update to pack-prefixed form (e.g. `lumi-discover` → `research:lumi-discover`). Skill filenames and slash-command names are unchanged.

---

## [0.3.0] - 2026-05-02

### Added
- `extract_pdf.py` shipped as core PDF extractor for all installs (no opt-in required)

### Migration
- No schema or API changes. No migration needed.

---

## [0.2.0] - 2026-05-02

### Added
- Full installer with pack system (`core`, `research`, `reading`)
- CI matrix and package readiness checks (`ci:idempotency`, `ci:package`)
- Agent context files: `CLAUDE.md`, `AGENTS.md`, dev guide, sandbox helper
- `.gitignore` for `node_modules`, `__pycache__`, `.env`, editor files
- Skills output flattened to `.agents/skills/lumi-*` layout
- Installer: yellow LUMINA WIKI banner, 5-prompt flow, 3-file manifest
- README: badges, language links, end-user docs
- Tagline: "Where Knowledge Starts to Glow"
- ROADMAP: v1 daily-fetch and v2 source/ranking expansion plans

### Changed
- `.agents/skills/` output renamed from nested layout to flat `lumi-*` prefix

### Migration
- Fresh install from v0.1: re-run `npx lumina-wiki install --yes`. Existing `raw/` and `wiki/` content is preserved.

---

## [0.1.0] - 2026-05-01

### Added
- Initial npm package scaffold
- Core scripts: `wiki.mjs` (graph/frontmatter engine), `lint.mjs` (9 checks), `reset.mjs`, `schemas.mjs`
- 14 skills locked: 6 core (`/lumi-init`, `/lumi-ingest`, `/lumi-ask`, `/lumi-edit`, `/lumi-check`, `/lumi-reset`), 4 research, 4 reading
- Installer entry point `bin/lumina.js` (ESM, lazy imports, <300 ms cold start)
- Atomic write discipline (`atomicWrite` with `fd.datasync()` + rename) throughout
- `safePath()` path validation rejecting `..`, absolute paths, Windows drive letters
- Bidirectional link enforcement; `raw/` read-only except `raw/tmp/` and `raw/discovered/`
- PRD, architecture docs, and v0.1 quick-spec

### Migration
- First release. No prior version to migrate from.

---

[Unreleased]: https://github.com/tronghieu/lumina-wiki/compare/v1.16.1...HEAD
[1.16.1]: https://github.com/tronghieu/lumina-wiki/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.5...v1.16.0
[1.15.5]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.4...v1.15.5
[1.15.4]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.3...v1.15.4
[1.15.3]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.2...v1.15.3
[1.15.2]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.1...v1.15.2
[1.15.1]: https://github.com/tronghieu/lumina-wiki/compare/v1.15.0...v1.15.1
[1.15.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.13.2...v1.14.0
[1.13.2]: https://github.com/tronghieu/lumina-wiki/compare/v1.13.1...v1.13.2
[1.13.1]: https://github.com/tronghieu/lumina-wiki/compare/v1.13.0...v1.13.1
[1.13.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.10.1...v1.13.0
[1.12.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.10.1...archive/1.12.0
[1.5.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/tronghieu/lumina-wiki/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.9.1...v1.0.0
[0.9.1]: https://github.com/tronghieu/lumina-wiki/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/tronghieu/lumina-wiki/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/tronghieu/lumina-wiki/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/tronghieu/lumina-wiki/releases/tag/v0.1.0
