# Changelog

Version = tag; all crates of the workspace carry the same version (ADR 0064, number scheme 0.N.x: appending = x, a break = N). No tag is set by the work branch.

## 0.1.0

### English

- `fs-lib-rank` has its own repo, one source instead of two copies (planning module and board module). The library source is unchanged from the one published as `fs-rank` 0.3.2; one test moved over from the board copy (`between_works_after_many_inserts_at_the_top`). `fracindex` stays pinned at `=0.4.1`.
- No `Cargo.lock` is committed (library).
- Written with the help of Claude (Anthropic).

### Deutsch

- `fs-lib-rank` hat ein eigenes Repo, eine Quelle statt zwei Kopien (planning-module und board-module). Der Bibliotheks-Code ist unverändert gegenüber der als `fs-rank` 0.3.2 veröffentlichten Fassung; ein Test kam aus der Kopie im board-module dazu (`between_works_after_many_inserts_at_the_top`). `fracindex` bleibt fest auf `=0.4.1`.
- Kein `Cargo.lock` im Repo (Bibliothek).
- Geschrieben mit Hilfe von Claude (Anthropic).
