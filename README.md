**English** | [简体中文](README_ZH.md)

# BoardForge Kit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/#kanban)
>
> A clickable HTML recreation of the board below — drag a card, overfill a WIP lane, move a batch and undo it. No install, no signup: the voice and AI chat demos are on the same page, together with all ten kits.

**A kanban board that survives a real sprint: fractional rank keys, atomic moves with typed refusals, WIP limits, batch undo and saved filter views — zero third-party dependencies.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="The board on a tablet and a phone, a full lane refusing a drop, search highlights, the card sheet and dark mode" width="880">
</p>

This repository is the public showcase. The source code is a commercial package, sold on
[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-boardforge-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit) and
[Codester](https://www.codester.com/items/78291/boardforge-kit-flutter-kanban-board-engine).
No `.dart` files live here.

---

## The board you keep rebuilding

Every app with a kanban view ends up rewriting the same three things, and every rewrite starts with
"how hard can it be".

**1. One drag rewrites the whole lane.** `order` as an `int` per card means dropping card 2 above
card 1 renumbers every card below it — hundreds of rows, a visible jump, and a lost update when two
devices drag at once. BoardForge orders cards with **fractional rank keys**: a card dropped between
two neighbours gets one new string, computed from those two only. Nothing else in the lane is
touched, and the order survives a merge.

**2. The WIP limit is decoration.** A lane titled "In progress · max 3" that accepts a fourth card is
a label, not a rule. Every move goes through one engine that counts the destination lane's
occupancy, adds the incoming cards, and returns a typed `wipLimit` rejection instead of writing the
row. The lane paints itself red while the drag hovers it, so the refusal is visible before the
finger lifts.

**3. Undo rewinds one card out of five.** Batch moves are the norm on a board — select three, send
them to Review — and an undo built from inverse operations restores one and leaves the board
half-moved. BoardForge keeps **immutable board snapshots**, so a batch move is one step, one label,
one undo.

<p align="center">
  <img src="showcase/screen-2-board.png" width="620" alt="Four lanes with WIP badges: 4/5, 3/3, 2/2">
  <br>
  <img src="showcase/screen-5-drag.png" width="400" alt="A drop indicator between two cards">
  <img src="showcase/screen-7-wip.png" width="400" alt="A full lane turning red under a drag">
</p>

## What you get

| Area | Included |
| --- | --- |
| **Rank keys** | `RankKey` — base62 fractional index: `between`, `after`, `before`, `sequence`. Keys never end in `0`, comparison is plain string order, and a thousand appends still sort on about a dozen characters |
| **Board model** | `Board`, `BoardLane`, `BoardCard` — immutable, rank-ordered, with `validate()` for imported data, labels, checklists, assignees, priority, due dates and a blocked reason |
| **Move engine** | `BoardMover` — single and batch moves, same-lane index adjustment, WIP limits, `moveToEnd`, `rebalance`, `wouldExceedWip`, typed rejections (`noSuchCard`, `noSuchLane`, `wipLimit`, `unchanged`, `emptySelection`) |
| **Undo** | `BoardHistory` — bounded snapshot stack with labels, redo, and redo cleared on a new edit |
| **Selection** | `BoardSelection` — toggle, shift-range over the visible order, select-all, `retain` after deletion, batch extraction in board order |
| **Saved views** | `BoardQuery` — multi-token text search with highlight spans, AND/OR label filters, priority, due buckets, assignee, blocked-only, and three sorts |
| **Dates** | `DueBucket` and `civil_day` — overdue / today / tomorrow / this week / next week / later on calendar-day numbers, so a daylight-saving night cannot move "today" |
| **Controller** | `BoardController` — one `ChangeNotifier`: view, selection, drag session, undo, add/edit/delete, clock injection |
| **Widgets** | `BoardView` with edge auto-scroll while dragging, `BoardLaneColumn` with WIP badges and a drop target in every gap, `BoardCardTile`, `BoardToolbar`, `CardDetailSheet`, empty states |
| **Theme** | `BoardThemeData` as a `ThemeExtension`: light and dark from one seed, eight label colours, five lane colours, fallback to the ambient `ColorScheme` |
| **Demo** | *Lumen Notes*: a five-lane sprint board with 15 cards, one full lane, one overdue card, one blocked card and a selectable batch move |
| **Quality** | `flutter analyze` clean, **292 tests**, 320/360/430 dp at 1.0×/2.0×/3.0× text, light and dark, right-to-left, and the shipped ZIP re-tested from a clean directory |

<p align="center">
  <img src="showcase/screen-1-phone.png" width="230" alt="The board on a phone">
  <img src="showcase/screen-3-search.png" width="230" alt="Search with highlighted matches">
  <img src="showcase/screen-6-sheet.png" width="230" alt="The card detail sheet">
  <img src="showcase/screen-9-dark.png" width="230" alt="Dark mode">
</p>

## How a move works

```dart
final MoveResult result = controller.moveCard(
  cardId: 'c-toolbar',
  toLaneId: 'review',
  index: 0,                  // the drop slot as it is displayed now
);
if (!result.ok) {
  showSnack(result.detail!); // "Review is limited to 2 cards"
}
```

- `index` runs from `0` to `laneLength` (which appends); for a same-lane move the engine subtracts
  the cards that sat above the drop point.
- Only the moved cards receive a new rank. A drag is O(1) writes, not O(lane).
- A refused move returns a typed `failure` and a ready-made `detail`, and records no undo step.
- Undo stores the previous board, so a batch move is one step and a rename does not pollute the
  history with per-keystroke edits.

## Rank keys

```dart
RankKey.first();                  // '0V'
RankKey.between('0V', '0W');      // '0VV'  — drop between the first two cards
RankKey.after('0V');              // '0W'   — append
RankKey.before('0V');             // '0F'   — prepend
RankKey.sequence(4);              // ['0V', '0W', '0X', '0Y'] — rebalance a lane
```

The alphabet is ordered the way ASCII sorts it, so comparison is plain text order. Keys never end in
`0`, which is what leaves room underneath them; `between` throws rather than return a key that sorts
on the wrong side.

## Saved views

```dart
final BoardQuery view = const BoardQuery()
    .toggleLabel('bug')          // one label = OR
    .toggleLabel('design')       // two labels = AND
    .withDue(DueFilter.thisWeek)
    .withSort(BoardSort.dueDate);

controller.setQuery(view);
```

- Text is split into tokens; every token must appear in the title, notes, assignee or a label name.
- Highlight spans are matched over the original string, so a title whose lower-case form is longer
  (`İstanbul`) still highlights the right characters.
- Due buckets are calendar days, not durations; weeks start on Monday, and buckets survive a clock
  change because they compare civil day numbers.

## What is demo and what you connect

The *Lumen Notes* board and its 240 ms "fetch" are local. There are no network calls, keys or
accounts, and changes live in memory until the app restarts. Persistence, sync, conflict resolution
and authentication are yours to build — the controller's immutable snapshots and typed results are
the seams to put them behind, and the README inside the package describes each one.

## Requirements

- Flutter 3.35 or newer (verified on 3.50.0 / Dart 3.14.0)
- Dart SDK >= 3.9.0 < 4.0.0
- No third-party packages
- No `android/` or `ios/` folders: run `flutter create` for your package name, then copy `lib/` and
  `pubspec.yaml` over it

## Licence

Commercial licence: use the source in unlimited apps, modify it, ship it closed source. Do not
resell or publish the source itself. See [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).

## Where to buy

- Gumroad — $1.90: https://stephencolor.gumroad.com/l/flutter-boardforge-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit
- Codester — $15: https://www.codester.com/items/78291/boardforge-kit-flutter-kanban-board-engine
- The other nine kits in the series: https://www.codester.com/StephenColor

## Verified Tests & Fixed-Bug Log

- **Test suite — 292 tests: 292 passed, 0 skipped, 0 failing.** `flutter analyze`: clean (verified on Flutter 3.50.0 / Dart 3.14.0).
- **Real bugs found after the suite was green: 1** — demo entry · clock.
- **From the bug log (quoted from the audit record):**

> No lib/main.dart, and BoardDemoApp() tripped an assert in debug; the one legal no-controller call also froze the clock. The board engine itself was the cleanest of the seven audited.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 1,731 tests and 20 real bugs across the ten Flutter kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** README, licence and screenshots live here; the full source (`lib/` and its 292-test suite) is the commercial package. No `.dart` files live here.
- **Stack and requirements:** Flutter 3.35+ (verified on 3.50.0 / Dart 3.14.0), Dart SDK >= 3.9.0 < 4.0.0; no third-party packages.
- **The demo is local and in memory.** The *Lumen Notes* board and its 240 ms "fetch" make no network calls, need no keys or accounts, and changes live in memory until the app restarts.
- **Persistence, sync, conflict resolution and authentication are not included** — the controller's immutable snapshots and typed results are the seams to build on top of, and the README inside the package describes each one.
- **No `android/` or `ios/` folders:** run `flutter create` for your package name, then copy `lib/` and `pubspec.yaml` over it.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full source (`lib/`), the 292-test suite, screenshots, README (EN + ZH), `CHANGELOG.md` and the commercial licence. Before buying, [try the clickable demo on the series demo page](https://stephencolor.github.io/flutter-ai-starter-kit/#kanban): drag a card, overfill a WIP lane, move a batch and undo it — no install.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the source in unlimited apps you own or build for clients, modify it and ship it closed source. Reselling or republishing the source itself is not allowed. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Flutter kits for **$14.90** in the [Flutter Production Suite bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit) (vs $19.00 bought one at a time).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-boardforge-kit">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | **BoardForge Kit** *(this kit)* | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
