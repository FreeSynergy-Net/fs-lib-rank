# FreeSynergy Rank: keep a hand-sorted list in order

**A building block. Two neighbours go in, a key for the place between them comes out.**

`fs-lib-rank` is a small Rust library for the order people make by hand, for example cards in a column. A new key is made from the neighbours of the place: between two items, at the top or at the end. No other item is rewritten. Stored as text, the keys sort in a database like they do in memory. It is a thin adapter around the crate [`fracindex`](https://crates.io/crates/fracindex) (exact pin `=0.4.1`, feature `jitter`), so two writers with the same neighbours get different keys.

## What it does not do

- It stores nothing and knows nothing about the items it orders.
- It has no ordering algorithm of its own; that is `fracindex`.

## Part of FreeSynergy

FreeSynergy is a family of programs that are free for everyone, forever, and that keep your data yours. The documentation, the manifesto and the overall plan live in [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation); the reading version is at <https://freesynergy.github.io/fs-documentation/>.

## For developers

- Workspace crate: `fs-lib-rank` (registry `freesynergy`). Entry points: `Key::place`, `Key::to_text`, `Key::from_text` (pattern: Adapter).
- Gates: `cargo fmt --check`, `cargo clippy --workspace --all-targets --all-features -- -D warnings -W clippy::pedantic`, `cargo test --workspace --all-features`. Minimum Rust 1.89.
- Licence: MIT OR Apache-2.0. Claude (Anthropic) helped write this code; the work is checked by tests.
- Origin: the crate lived in the planning module and the board module; versions up to 0.3.2 were published from the planning module.

---

# FreeSynergy Rank: eine von Hand sortierte Liste in Ordnung halten

**Ein Baustein. Zwei Nachbarn gehen hinein, ein Schlüssel für den Platz dazwischen kommt heraus.**

`fs-lib-rank` ist eine kleine Rust-Bibliothek für die Reihenfolge, die Menschen von Hand machen, zum Beispiel Karten in einer Spalte. Ein neuer Schlüssel entsteht aus den Nachbarn des Platzes: zwischen zwei Einträgen, ganz oben oder am Ende. Kein anderer Eintrag wird umgeschrieben. Als Text gespeichert sortieren die Schlüssel in der Datenbank wie im Speicher. Es ist ein dünner Adapter um das Crate [`fracindex`](https://crates.io/crates/fracindex) (fester Pin `=0.4.1`, Feature `jitter`); zwei Schreibende mit denselben Nachbarn bekommen darum verschiedene Schlüssel.

## Was es nicht tut

- Es speichert nichts und weiß nichts über die Einträge, die es ordnet.
- Es hat keinen eigenen Sortier-Algorithmus; das ist `fracindex`.

## Teil von FreeSynergy

FreeSynergy ist eine Familie von Programmen, die für alle frei und für immer frei sind und deine Daten bei dir lassen. Dokumentation, Manifest und Gesamtplan liegen in [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation); die Leseversion ist <https://freesynergy.github.io/fs-documentation/>.

## Für Entwickelnde

- Workspace-Crate: `fs-lib-rank` (Registry `freesynergy`). Einstiege: `Key::place`, `Key::to_text`, `Key::from_text` (Pattern: Adapter).
- Lizenz: MIT OR Apache-2.0. Claude (Anthropic) hat beim Schreiben geholfen; die Arbeit wird durch Tests und eine unabhängige Prüfung abgesichert.
- Herkunft: das Crate lag im planning-module und im board-module; die Versionen bis 0.3.2 wurden aus dem planning-module veröffentlicht.
