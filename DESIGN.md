# fs-lib-rank: Design

`fs-lib-rank` is the hand-order library of FreeSynergy, used by the board and planning modules. Its one responsibility: a key for a place in a hand-ordered list.

Pattern: Adapter (`Key` wraps `fracindex::Fracindex`, exact pin).

## Rules

- A new place never rewrites other items.
- The text form (lowercase hex) sorts like the key.
- Every key made between, before or after neighbours carries a random tail (jitter).

## Not here

Storage, boards, columns, cards, merging of conflicting edits.
