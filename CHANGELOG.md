# Changelog

## [1.3.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.3.0] - 2026-12-09

### Added
- Twice as many English words: 3,583 (was 1,687), on all five levels:
  919 (was 458), 817 (396), 709 (339), 631 (280) and 507 (214). The game
  still remembers the last 4,000 words it dealt, so it goes through the
  whole bank before repeating one. Words already dealt to English players
  stay in the history; the draws themselves change, since they come from a
  bigger bank.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- French words no longer include characters still under copyright or
  trademark: Astérix, Obélix, Tintin, Zorro, Superman, Batman and Babar
  are replaced by Barbe Bleue, Petit Chaperon rouge, Phileas Fogg,
  Ali Baba, Chat botté, d'Artagnan and Belle au bois dormant. Word counts
  are unchanged.

## [1.2.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.2.8] - 2026-12-09

### Fixed
- The countdown reads the clock instead of counting ticks: a tick that runs
  late (slow repaint) no longer stretches the turns, and the time the reader
  sleeps is not counted.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.
- Each second only the clock is repainted, not the whole screen (less work
  for the reader's single core).

## [1.2.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.2.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.2.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.2.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.0] - 2026-11-10

### Added
- Twice as many French words: 3,378 (was 1,687), on all five levels. The
  game remembers the last 4,000 words it dealt (was 2,000), so it goes
  through the whole bank before repeating one.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game no longer sticks for good: the game
  now starts in KOReader's language (French when KOReader is in French),
  and a language picked in the game holds until KOReader's language changes.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Changed
- Words are remembered across games until the whole difficulty level has
  been played (the whole bank, instead of the last 400 words), and as soon as
  they are dealt rather than at the end of a game. The words already
  remembered are carried over.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: a word-guessing party game for four players (two teams of
  two), inspired by the classic TV word-guessing game format.
- Qualification: 4 rounds of 30 s per team, 5 words per round, clue-giver and
  guesser swapping roles every round; Found / Pass (back to the end of the
  list) / Forbidden! (word lost) / Undo. Hand-over screen before every turn.
- Tie-break on equal scores: one word for both teams, clue-givers alternating
  every 10 s (whose turn it is shown in a black banner), a forbidden clue
  eliminates.
- Final: 5-level prize pyramid (1 000 · 2 500 · 5 000 · 10 000 · 20 000, fake
  euros or points), 5 words in 1:30 out of 10, 9, 8, 7, 6, at most 3 clues per
  word, Pass = lost; stop and keep or continue after each level; safety level
  2; a one-time joker previewing the next level's first 5 words.
- Optional partner swap in rounds 3–4 with an individual ranking.
- Rules in English and French with the list of forbidden and allowed clues.
- 1687 French and 1687 English words, written natively, tagged by difficulty
  1–5, with famous people, places and characters from level 2 up; one file
  per language, loaded only when played.
- Save/restore: an interrupted turn resumes on its hand-over screen.
