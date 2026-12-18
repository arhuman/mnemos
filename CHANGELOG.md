# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- 2026-12-18: the `mnemos-okf` skill description is cut from 1,853 to 315
  characters, so Claude Code lists it whole instead of truncating its TASK
  trigger; the six trigger cases move, unchanged, to a "When to use" section of
  the skill.

## [0.4.0] - 2026-10-26

### Added
- 2026-10-26: `[[security.accept]]` entries in `mnemos.toml` declare a secret
  scanner finding known not to be a secret, such as an all-zero placeholder
  token. An entry names the rule, the matched keyword, the exact value, path
  globs and a reason; it drops that one finding, so any other finding still
  skips the file, and remembered text is never exempt. Entries that could never
  match are rejected at load. Ingest debug-logs each accepted finding with its
  rule and reason, never its value.
- 2026-10-10: `mnemos hook stop`, a Claude Code `Stop` hook that writes one
  condensed journal entry per turn (request, files touched, final assistant text)
  under `kb/journal/<date>/`. Gated by `[mcp].allow_write`, secret-scanned, and
  silent on every failure. The bundled hook settings wire it.
- 2026-10-10: journal review surface. `mnemos journal pending` and the
  `mnemos.journal_pending` tool list journal entries not yet reviewed, oldest
  first. `mnemos journal promote` and `mnemos.journal_promote` (under
  `[mcp].allow_write`) stamp `promoted_to` on an entry once its content lives in a
  kb document, or `none` when nothing was worth keeping; an entry is never stamped
  twice.
- 2026-10-10: the `mnemos-okf` skill's CONSOLIDATE mode reviews pending journal
  entries: it promotes only what an entry states explicitly into kb documents,
  then records each outcome with `mnemos.journal_promote`.
- 2026-10-10: `mnemos journal prune --older-than 30d` lists reviewed journal
  entries past the age (dry run); `--apply` deletes them and requires
  `[mcp].allow_delete`. Entries without `promoted_to` are never pruned. A dated
  directory left holding only its `log.md` is removed with it; an `index.md` is
  never touched.
- 2026-10-10: `mnemos search` prints `superseded by <uri>` under a superseded
  hit, with `(not in the index)` when the replacement is not indexed.

### Changed
- 2026-10-11: `mnemos hook session-start` labels a working-set line with its
  collection inside the parentheses, `title (collection: uri)`, instead of
  between the title and the uri.
- 2026-10-10: the Go toolchain is 1.27.2, which fixes 8 standard library
  vulnerabilities reported by govulncheck; golangci-lint moves to v2.14.0.
- 2026-10-09: `docs/remote-access.md` documents using mnemos on a remote host
  over SSH, and the README documents connecting opencode.

### Removed
- 2026-09-30: the `mcp.transport` config key (`transport` under `[mcp]`). It
  never changed anything: `mnemos serve` always served stdio. A `mnemos.toml`
  that still sets it loads unchanged; the key is ignored.

## [0.3.0] - 2026-09-28

The first release: an FTS5 MVP plus capture. The default binary is lexical,
pure-Go, and cgo-free; semantic/hybrid search is implemented and ships behind the
`embed` build tag.

### Added
- Single cgo-free Go binary bundling an MCP server, indexing pipeline, SQLite
  store, full-text search, an incremental file watcher, and an admin CLI.
- Indexing pipeline: directory scanning, content-hash change detection, and
  chunking for text, Markdown, and Go source, with token-aware splitting. A
  Markdown document's stored `documents.title` honors an explicit frontmatter
  `title:` (falling back to the first heading, then the first non-empty body
  line), so an OKF document is no longer mislabelled by its first `##` heading
  in `search`/`context`/`list`. Existing documents pick up the corrected title
  on their next re-ingest (unchanged files are content-hash-skipped).
- Lexical retrieval over SQLite FTS5 with bm25 ranking; frontmatter `tags`/`type`
  contribute fuzzy ranking signals. Citations report `uri#section` and line ranges.
  Search over-fetches a candidate pool before applying the heading-path boost, so
  a boosted chunk can be promoted into the top results instead of being truncated
  by the bm25 `LIMIT`.
- Result shaping at the MCP boundary to cut follow-up `read` calls and response
  size (plan §3.3): `search`/`context` return the real `documents.title` and
  `modified_at` instead of a heading-derived label; a heading/tag-only hit whose
  content snippet is empty falls back to its heading path rather than a blank
  line; `context` defaults to `group_by=document` (best chunk per document, with
  `group_by=chunk` for the flat listing) and trims the low-relevance tail at a
  relevance cliff; `context`/`read` accept `max_chars`/`max_tokens` budgets (with
  a `truncated` flag) and `read` accepts `section`/`lines` to scope a document to
  a subset of its chunks; `search` scores are rounded to one decimal.
- Native OKF (Open Knowledge Format) support: frontmatter, cross-link edges
  (stored), and `index.md` structure handling.
- MCP tools: `search`, `read`, `context`, `list`, `related`, `remember`, `okfy`,
  `forget`, `move`. Write/delete tools are gated behind `allow_write` /
  `allow_delete`.
- Link-graph traversal: `related` (MCP tool and CLI) returns a document's 1-hop
  neighbors, the outbound links it contains and the inbound backlinks that point
  at it (document-level, directed). Dangling outbound targets surface with
  `resolved:false`; neighbors honor the `[security].visibility.deny` boundary.
  Backed by a new `idx_links_dst_doc` index so inbound lookups no longer scan the
  whole links table.
- Graph-assisted retrieval (`[search] graph_expansion`, off by default): a
  `GraphRetriever` wraps the lexical/hybrid retriever and, when a query
  under-fills the limit, fills the empty slots with the top hits' 1-hop link
  neighbors (decayed seed score, first-chunk citation). It never reorders or
  evicts base results, so ranking metrics cannot regress; it respects the
  visibility deny list and skips dangling targets. Tunable via `graph_seed_depth`
  and `graph_decay`. Gated by eval: `mnemos eval <bundle> --graph-expansion`
  measures held-out Hit@1/Recall/MRR with expansion on (flat on git-recipes), and
  `mnemos eval --graph` now reports the actual GraphRetriever hit@K (0.20 -> 0.80
  on the graph-answerability bundle).
- Opt-in link-neighborhood injection: `mnemos.read` and `mnemos.context` accept
  `follow_links` (plus `link_limit` / `link_direction`) to attach a document's
  1-hop neighbors to the response. Off by default and best-effort (it never fails
  an otherwise-successful read/context); context computes neighbors once per
  document across the result set. Justified by the graph-answerability eval below.
- Graph-answerability eval (`mnemos eval <bundle> --graph`): reads a curated
  `cases.json` and measures whether 1-hop link-neighborhood injection surfaces the
  answer document that plain lexical search misses, reporting direct hit@K,
  neighbor inclusion, lift, and recovered-misses. Ships with the
  `examples/graph-answerability` bundle. This is the instrument that must justify
  read/context neighborhood injection before it is built; the existing held-out
  eval cannot, because injection does not change ranking. Also adds neighbor-query
  and read-vs-read+inject benchmarks for the injection cost side.
- Move (`mv`/`mnemos.move`) un-indexes old URIs before the on-disk rename, so a
  failure never leaves phantom URIs in the index; directory moves are best-effort
  and report an aggregated error, and the count of orphaned inbound links is
  surfaced to the caller. See ADR 0004.
- CLI: `init`, `ingest`, `search`, `ls`, `related`, `eval`, `watch`, `serve`,
  `status`, `version`, `models install`, `reindex`, `validate`, `task list`,
  `forget`, `mv`, `okfy`, `edit`.
- `mnemos edit <uri>` opens an OKF document in a three-pane terminal editor
  (bubbletea): navigate the link graph (outbound links, backlinks, semantically
  similar documents), cycle enum frontmatter fields with schema awareness, retype
  tag lists, and edit the body in `$EDITOR`. Saving reindexes the single document,
  and navigating away from unsaved changes saves first. It is gated by
  `[mcp].allow_write`. Frontmatter is patched positionally rather than remarshalled,
  so key order, inline comments, blank lines and quoting styles survive an edit
  byte for byte. Embeddings are not recomputed on save; the status bar says so.
  `m` moves or renames the open document (same `[mcp].allow_delete` gate as
  `mnemos mv`): it saves through the navigation gate, prompts for the new path,
  and `tab` opens a fuzzy-filtered picker of the directories that already hold
  documents. The editor reopens at the new uri and reports any inbound links left
  pointing at the old path.
- `reindex --content` re-parses and rewrites every already-indexed document from
  its on-disk file, bypassing the unchanged-file content-hash skip, so a parser or
  schema change (e.g. the frontmatter-title fix) propagates to the whole index
  without editing files. It walks the documents table, preserving each document's
  stored collection, and leaves rows whose file has vanished in place. Rewriting
  chunks cascades away their embeddings, so it advises a follow-up
  `reindex --embeddings`; `--content` and `--embeddings` may be combined (content
  runs first). Normal ingest/watch stay hash-skip-fast (the new `ingest.Options.Force`
  defaults off).
- Incremental file watcher with debounce/coalescing that reindexes changed files
  and removes deleted ones.
- Retrieval-quality evaluation (`mnemos eval`) over OKF bundles: auto-derived
  held-out query→source pairs reporting Hit@1 / Recall@12 / MRR@12 against a
  committed baseline.
- Collection visibility boundary: `[security].visibility.deny` lists collections
  hidden from every query surface (`search`, `context`, `list`, `task`), enforced
  server-side in the query layer — a denied collection never surfaces even when a
  caller names it explicitly. Empty by default (nothing hidden), so a single-store
  KB stays fully visible until configured. `search` results and `context` blocks
  now also carry their `collection` as a provenance label. See plan §5.2.
- Security: stdio-only MCP server, read-only by default, path-confinement guard
  (rejects `..` traversal, symlink escapes, `.mnemos/` access, and configured
  exclusion globs), and secret-scanning of captured content before write/index.
- `list`/`mnemos.list` confine the `path` prefix to the tree root: a prefix that
  escapes the root (e.g. `../`) is refused and returns no entries, rather than
  walking the parent directory and returning metadata from outside the tree. The
  write/delete confinement guard always rejects paths matching `[security].exclude`,
  independent of the `[security].exclude_secrets` indexing toggle.
- Semantic + hybrid retrieval behind the `embed` build tag: local ONNX
  embeddings (cgo-free via gomlx/onnx-gomlx), `mnemos models install`,
  `mnemos reindex --embeddings`, and `--semantic` on `search`/`eval`. The cosine
  scan scores each candidate directly from the stored vector bytes (no per-chunk
  `[]float32` decode), skips the `chunks`/`documents` joins when no document
  filter is set, and runs its lexical and vector passes concurrently: roughly 40%
  faster and ~15 MB less garbage on a 10k-chunk unfiltered query, while staying an
  exact brute-force scan. `BenchmarkVectorSearch` / `BenchmarkHybridSearch` back
  the numbers. See ADR 0003.
- Benchmarks for the chunking (`BenchmarkDispatch`, `BenchmarkDispatchLarge`) and
  ingestion (`BenchmarkPipelineRun`, `BenchmarkIngestPath`) hot paths. New
  `make bench` (full run) and `make bench-smoke` (run each once) targets; CI runs
  the smoke pass with `-benchtime=1x` on every push so benchmarks cannot rot.
- `[indexing].max_file_bytes` config (default 4 MiB) caps the size of any single
  file read into memory during ingestion; oversize files are skipped with a
  warning instead of read whole, bounding memory under the parallel pipeline. Set
  to 0 to disable.
- Version metadata stamped via `-ldflags -X` (`mnemos version -v`).
- Optional Claude Code `mnemos-okf` skill bundled under `skills/`.
- `mnemos-okf` skill reworked from three modes to six: RECALL (bounded to two
  searches), CAPTURE (inbox-first with hard exclusions), OKF, plus RESTORE
  (session working set with citations), TASK (tasks as `type: task` documents
  with state/history split and silent auto-creation), and CONSOLIDATE
  (five-bucket triage, dedup into canonical docs, conflicts surfaced instead of
  overwritten, journaled passes). Frontmatter contracts and the full
  consolidation procedure live in `references/task-schema.md` and
  `references/consolidation.md`, read on demand.
- Native `mnemos hook session-start` and `mnemos hook recall` subcommands
  (plan §4.1-4.2) replace the former multi-process, `jq`-dependent hook shell
  pipelines. Each is one Go process that reads the Claude Code event JSON from
  stdin and resolves the workspace first, staying completely silent (no output,
  exit 0) when the project has no mnemos workspace so an uninitialized project
  never leaks the global store. `session-start` injects the scoped working set
  (open `in_progress`/`todo` tasks — never `done` — and recent decisions),
  labelling lines by collection when the global store is in scope, under a
  `--max-tokens` cap. `recall` extracts salient (stopword-stripped) terms from
  the prompt, runs a lexical-only search (never loads the embedding model in the
  hot path), and injects the top cited hits — staying silent on no hits and on
  input that is neither cue-phrased nor question-shaped, so it no longer injects
  "no results" noise.
- Claude Code hooks example at `skills/mnemos-okf/hooks/settings.example.json`
  wires those subcommands to `SessionStart` (at startup, resume, and after
  compaction) and `UserPromptSubmit`; no `jq` dependency.
- `make install-hooks` target merges those hooks into `~/.claude/settings.json`
  idempotently (marker-keyed, keeps a `.bak`); `install-skill` now calls it so a
  single install both copies the skill and activates its hooks. `SKIP_HOOKS=1`
  opts out.
- `examples/project-memory/`: OKF-conformant project-memory bundle (status,
  constraints, decisions, tasks with state/history split, consolidation journal)
  demonstrating `mnemos add` and `mnemos task list`.
- README: memory loop and hook automation documented under "Connect Claude Code".
- Recency ranking: `mnemos search --recent` (or `[search] temporal_weight` in
  `mnemos.toml`) discounts a result by its document's age, halving its score every
  `temporal_halflife` (default `168h`). Off by default, so an unconfigured search
  ranks exactly as before. A document the indexer could not date, or one dated in
  the future, keeps its score rather than being buried.
- Supersession: a document carrying `superseded_by: <uri>` in its frontmatter is
  demoted in ranking, never hidden or deleted, and every hit carries the
  replacement uri plus whether it resolves to an indexed document. Resolution
  follows exactly one hop; a dangling target or a self-reference reports
  unresolved rather than erroring. Demotion also applies to documents reached
  through graph expansion, so it cannot be bypassed by arriving as a link
  neighbor. See `docs/adr/0010-supersession-semantics.md`.
- Journal tier (storage): a document declaring OKF `type: Journal` is stamped as
  a journal entry at ingest and tracked by a stored flag rather than a uri
  prefix, so it stays classified across a move or a rename. Existing databases
  migrate with every row defaulting to non-journal, leaving retrieval unchanged.
  See `docs/adr/0011-journal-tier.md`.
- Journal tier (search): journal entries are excluded from ranked retrieval by
  default on every surface, including graph expansion, so transcripts never
  compete with citable knowledge. Opt in with `mnemos search --include-journal`
  or the `include_journal` parameter on `mnemos.search`; `read` and `list` are
  unaffected and still see the journal.

### Fixed
- `reindex --embeddings` no longer panics on CRLF text. The sugarme tokenizer's
  `Precompiled` normalizer crashes on any input containing `\r\n`, which killed
  the whole reindex on Windows corpora; the embedder now folds CRLF and bare CR
  to LF before tokenizing (#30).
- `embeddings.model` records the model that actually ran instead of the
  hardcoded `all-MiniLM-L6-v2`. `Model()` now derives its identity from the
  loaded model directory, so a swapped or non-default model is no longer stored
  under a false label (#31).

### Added
- `[embedding].model` selects the embedding model. It names the directory under
  `~/.mnemos/models/` and is the identity persisted with every vector; unset
  means `all-MiniLM-L6-v2`. Changing it after indexing leaves existing vectors
  under the previous name, and semantic search only matches vectors whose model
  equals the active one, so rerun `mnemos reindex --embeddings` after a switch.
  `models install` still downloads only the built-in model; other models are
  placed in `~/.mnemos/models/<name>` by hand.

### Added
- Single `MNEMOS_DIR` workspace model (ADR 0005, Phase 2): one anchor from which
  every location derives — `kb/` (the knowledge base: tree root, URI namespace,
  write boundary), `kb/capture/`, `state/index.db`, `models/`, `mnemos.toml`.
  Resolved by precedence: `--config` > `--mnemos-dir` > `$MNEMOS_DIR` > project
  `./.mnemos` (discovered up to the git root) > the `~/.mnemos` default.
- `mnemos add <source> [--into <subpath>] [--mode copy|link]`: brings external
  content into the knowledge base and indexes it — the managed-store entry point.
  `copy` (default) snapshots; `link` symlinks a single file. (In-place directory
  linking is deferred to the external-source feature.)
- `mnemos init --global` initializes `~/.mnemos`; bare `init` creates a
  project-local `./.mnemos`.
- `mnemos migrate --from <old> [--to <dir>] [--move]`: relocates a pre-MNEMOS_DIR
  workspace into the `kb/` layout and reindexes (copy by default; the source is
  left intact unless `--move`).
- Root flag `--mnemos-dir`; `status` now reports the effective workspace (anchor,
  resolution source, kb root, index db).

### Changed
- MCP tool responses are serialized once on the wire instead of twice. Previously every
  response was emitted as both `structuredContent` and an identical mirrored `text` block;
  handlers now build the result explicitly and default to a single text block (the form
  the client already surfaces to the model), halving response bytes. A new
  `[mcp].result_mode` (`text` default, or `structured`/`both`) selects the shape; an
  unknown value is rejected at config load. Registering handlers with an untyped output
  also drops the advertised per-tool output schema (intended: it removes the hook the SDK
  used to auto-mirror, and trims the tool-surface token cost).
- Workspace resolution adds a `$CLAUDE_PROJECT_DIR` rung (precedence 4, after
  `$MNEMOS_DIR` and before the cwd walk-up): an unpinned `mnemos serve` in a Claude
  Code session resolves the session's project instead of leaking the global `~/.mnemos`.
  It fails closed: a signalled project with no `.mnemos` binds to its canonical
  uninitialized location so an absent database reports "run mnemos init" rather than
  silently serving the global KB. Bare invocations with no `$CLAUDE_PROJECT_DIR` still
  fall back to the global default. See ADR 0005 (amended). MCP `roots/list` resolution
  and a degraded no-workspace serve mode are deferred follow-ups.
- Configuration carries behaviour only (`[indexing]`, `[chunking]`, `[search]`,
  `[mcp]`, `[capture].defer_to_watcher`, `[security]`). All content and state
  locations are derived from `MNEMOS_DIR`, not configured.
- Ingestion now honors a document's own `collection:` frontmatter (the
  `--collection` flag is the fallback), so a re-index — including `mnemos migrate`
  — preserves each document's original collection.
- Document URIs are always relative to the kb root, regardless of the subtree
  passed to `add`/`ingest`/`watch`. A subtree ingest no longer mints short URIs
  that mismatch the on-disk path, so `ls`/`read`/`move` and citations share one
  namespace. (Glob matching stays anchored at the scan root.)
- Capture is the fixed `kb/capture` subdirectory; notes cite `capture/<file>`.
- `ingest <path>` confines its scan root to the kb, like `okfy`; an out-of-tree
  path is refused with guidance.

### Fixed
- `mnemos task list` now titles each task from its frontmatter `title:` (falling back to
  the heading-derived title only when absent), instead of always showing the first
  heading — so a task file whose first heading is `## Goal` no longer lists as "Goal". It
  also shows each task's collection, and filters `type`/`status` in SQL via `json_extract`
  (guarded by `json_valid`) rather than scanning every document and JSON-decoding it in
  Go. `ListFilter` gains `DocType`/`Status`.
- `mnemos.remember` to an explicit path now preserves a body's existing frontmatter
  instead of prepending a second block. Read-modify-write of a stateful document (a
  task state file, `status.md`, a decision) is lossless: the author's
  `status`/`priority`/`title` are no longer shadowed by a generated block that carried
  only `type`/`tags`/`timestamp`/`collection`, so a remembered `type: task` document
  groups correctly in `mnemos task list`. Inbox captures (no path) still generate
  frontmatter as before. New `ingest.PrepareOKF` seam; `RenderOKF` unchanged.

### Removed
- Config keys `[storage].path` and `[capture].dir`, and the layered
  `~/.mnemos.toml` + `./.mnemos.toml` discovery — superseded by the single
  `MNEMOS_DIR`/`mnemos.toml` workspace.

[Unreleased]: https://github.com/arhuman/mnemos/commits/main
</content>
