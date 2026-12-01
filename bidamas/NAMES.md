# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `shisutemu` | システム | system — process, filesystem, env, clock | 2026-08-03 | KEEP_WITH_NOTE | Katakana loanword for *system*, written honestly rather than forced into a kanji compound — the package is the HOST side of the runtime (the `sys` feature seam: process captures, filesystem, env, clock), and that is the surface the gloss pins to, so the name cannot read as "system" the abstraction. **Measured 2026-08-03** over `~/code/github/pleme-io/` (`rg --no-ignore`, `.git`/`target`/`node_modules` excluded): `shisutemu` = 6 hits, all inside blue (this package + the zenbu facade) — 0 fleet repos, 0 crates, 0 vocabulary entries, 0 repo names. Not a prefix of, nor prefixed by, any sibling: `shigoto` 仕事, `shikumi` 仕組み, `shinsuu` 進数, `shuugou` 集合, `seimei` 生命 all diverge from `shisutemu` at the second mora. The near-homophone worth carrying is the ENGLISH *system* / `sistemas` — the same gloss in roman scripts, which is exactly why the gloss is the runtime surface and not the bare word. 1 importer (zenbu). |
