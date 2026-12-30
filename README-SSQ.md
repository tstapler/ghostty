# tstapler/ghostty (ssq)

Fork of `ghostty-org/ghostty` carrying patches for stapler-squad's own `ghostty-vt.wasm` build.
`ssq/main` is upstream at a chosen commit plus our patches, one topic per commit, each with an
`Upstream-PR:` trailer. Tags are `ssq.N`. stapler-squad pins a commit SHA on this branch
(`scripts/ghostty-wasm-pins.txt`); workflow: `docs/how-to/ghostty-fork-workflow.md` in
github.com/tstapler/stapler-squad.

| Commit | Topic | Zig test | Upstream status |
|---|---|---|---|
| wasm: C API used by ghostty-web 0.4.0 | coder/ghostty-web's wasm API, unchanged | none | none (upstream main has its own C API) |
| terminal: DECSTR (CSI ! p) dispatches soft_reset | DECSTR via `Terminal.softReset` | `Terminal: softReset ...` | upstream main already has softReset |
| terminal: zero page memory on free for wasm builds | no ghost text from recycled pages | none yet | not yet proposed |
| wasm: export OSC 8 hyperlink URIs (`ghostty_terminal_get_hyperlink_uri`) | cells carry a terminal-wide link id (was 1/0) and the URI is readable by id | `hyperlink ids: ...` (6) | not yet proposed |

Base: `5714ed07a1012573261b7b7e3ed2add9c1504496` (2025-12-01, Zig 0.15.2).

## OSC 8 hyperlink ids: limits and fail-soft behaviour

`GhosttyCell.hyperlink_id` is a terminal-wide id from a per-terminal URI table, not ghostty's page-local id (which repeats on every page).
Ids are 1.. in first-seen order and are **never recycled**, because callers cache by id and reuse would point old cells at the wrong URL.
The table holds at most 65535 distinct URIs and 4 MiB of URI text. Past either limit a new URI gets id 0 (the cell is not a clickable link)
and `ghostty_terminal_hyperlink_dropped()` counts it once (the repeated-frame reads of one URI do not inflate it; the dedupe set is bounded
at 4096 URIs, after which every refusal counts). Existing ids keep resolving. An allocation failure is treated the same way.

