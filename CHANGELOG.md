# Changelog

The version lives in `CMakeLists.txt` and is printed by `--version`, alongside the version of
the engine this build is linked against.

## 2.6.0

**The Reckoner plays better, and its four presets now rank from Alpha, the weakest, to Delta, the
strongest.** The engine moves to 7.0.0:

- No preset plays a random card or bid any more. Each one weighs its choices over deals it
  imagines, and plays the best one or settles for a lesser one, as often as its preset says. None
  of them picks a choice it judges bad. Alpha, which played by rule, now imagines deals too.
- Gamma and Delta no longer bid far too high.

A seeded game with a Reckoner in it plays out differently than in 2.5.8, and so does the demo. The
other bots play as before.

## 2.5.8

**The Cyborg bids better.** The engine moves to 6.0.0, which changes three of the Cyborg's bids:

- When it bids last in a one-card round and may choose, it looks at its card. It used to bid 0 even
  with the ace of trumps.
- When it bids in the middle of a one-card round, it takes the earlier bids into account.
- When it opens a two-card round without a trump, it bids 0.

A seeded game with a Cyborg in it may play out differently than in 2.5.7. The other bots play as
before.

## 2.5.7

### Changed

- **A seed replays a different game than it did in 2.5.6**
  ([#39](https://github.com/conectionist/romanian_whist_terminal/issues/39)). With `--seed=S`,
  the deck is shuffled from `S` and each bot that draws at random was seeded with `S` plus its
  place among the bots. So the first bot, when it was a Reckoner or a Random bot, drew the same
  numbers that dealt the cards. Bots are now seeded from `S + 1` on, so none shares the deal's
  numbers. Every seeded game plays out differently from before, so a seed you noted down under
  an earlier version no longer replays that game.

## 2.5.6

### Fixed

- **"Press Enter" is shown only when the game waits for it**
  ([#35](https://github.com/conectionist/romanian_whist_terminal/issues/35)). With the output
  redirected, or with `--auto` or `--no-animate`, the game never waits after a trick or a round,
  but it still printed "Press Enter for the next trick" and the like: 122 times in
  `--demo --no-animate > log.txt`. These prompts are now left out. With `--auto`, pressing Enter
  as the prompt said skipped to the end of the round rather than to the next trick.
- **After the last round, the prompt says "Press Enter to see the final results"**, not "to deal
  the next round".
- **The title line has no trailing spaces.** "ROMANIAN WHIST" was padded on both sides, so every
  frame's title line ended in 23 spaces.

## 2.5.5

### Fixed

- **A bad value for `--seed` or `--delay` names the flag and what it accepts**
  ([#46](https://github.com/conectionist/romanian_whist_terminal/issues/46)). `--seed=-1` used to
  report "Unrecognised option", although `--help` lists the flag. It now says
  "Invalid value for --seed: '-1'" and expects a whole number from 0 to 4294967295. `--delay`
  expects a whole number of milliseconds, 0 or more.
- **A flag given without its value says so.** `--seed 42` reported "Unrecognised option: --seed".
  It now says "--seed needs a value: --seed=<n>", and `--delay` and `--reckoner-preset` do the
  same.
- **A seed or a delay must start with a digit.** A seed with a leading space was accepted, and so
  was a sign after it: `--seed=' +7'` replayed seed 7. Both are now refused, as `--seed=-0` is.
  `--delay` refuses them too, and `WHIST_DELAY_MS` ignores them, as it ignores any value it
  cannot read.
- **A delay too big to store is capped at 10 seconds** like any other delay past 10 seconds,
  rather than refused.

## 2.5.4

### Fixed

- **The hint says "you must play a trump (♠)" when that is the rule**
  ([#25](https://github.com/conectionist/romanian_whist_terminal/issues/25)). When you held none
  of the suit led but had a trump, the hint read "you must follow ♥", which is exactly what you
  could not do.

## 2.5.3

**The streak bonus and penalty pay every fifth round, not only the first.** The engine moves to
5.2.0, which starts a run of exact bids or misses over once it pays `+10` or `-10`. Ten exact bids
in a row now earn the bonus twice, and the Streak column counts towards the next payout: W1 to W4,
or L1 to L4.

## 2.5.2

**A security review, and the fixes it led to.** `docs/SECURITY_REVIEW.md` answers what you expose
yourself to by running the game: what the program can reach on your system, how it was tested and
what was found. In short, it cannot read or write your files, reach the network or start other
programs. The CI that builds the release binaries now pins the code it downloads to exact commits
and runs with read-only access unless a job needs more.

### Changed

- **A name the terminal would obey rather than show is asked for again.** Names are printed to
  the terminal as typed, so an escape sequence in one was obeyed rather than shown: it could
  recolour the screen, move the cursor or retitle the window. In a UTF-8 locale a name must now be
  well-formed UTF-8 with no control characters. In any other locale, the bytes such a terminal
  treats as controls are refused, and its own accented letters are accepted.
- **The 10-character limit on names counts characters, not bytes**, so an accented letter no
  longer counts as two.
- **An unknown or malformed flag is echoed with its control characters written out**, as `\x1B`
  and so on, rather than passed to the terminal.
- **On Windows, a name with an accented letter is usually refused** unless the console's input is
  UTF-8 (`chcp 65001`). Most such letters arrive in the console's own code page as bytes that are
  not UTF-8. The few that happen to form UTF-8 are accepted and drawn as other letters, as every
  such name used to be.

## 2.5.1

### Fixed

- **"Press Enter for the next trick" now waits for you** in a game you play
  ([#19](https://github.com/conectionist/romanian_whist_terminal/issues/19)). The Enter you
  pressed to play your card was left unread, and the pause after the trick took it as its own,
  so the next trick started before you could see who won. "Press Enter to see the round result"
  was skipped the same way. Every choice you type now takes its whole line, Enter included.
  Watching a game was never affected.
- **A choice takes only the first number on its line.** Before, `2 3` answered two prompts in a
  row; now the `3` is ignored. Put each answer on its own line when piping moves in.

## 2.5.0

**The Reckoner's presets are now Alpha, Beta, Gamma and Delta.** Engine 5.0.0 retired Easy,
Medium, Hard and Brutal because they promised a difficulty ladder the presets do not climb: in
play Hard is often no stronger than Easy or Medium, and Brutal overbids and regularly finishes
last. The new names promise nothing until the presets are retuned. They map to the old ones in
order, with the same knobs behind each, so every bot plays exactly as it did in 2.4.0 — a
`--demo --seed=N` transcript saved before this release still matches one made after it.

Requires **engine 5.0.0**, the first release with the new names.

### Changed

- **The "How should … play?" menu offers Reckoner (Alpha), (Beta), (Gamma) and (Delta)** as
  options 6–9, where (Easy), (Medium), (Hard) and (Brutal) were.
- **`--reckoner-preset` takes `alpha`, `beta`, `gamma` or `delta`**, and defaults to `gamma`,
  which is the old `hard`. The old names are not kept as aliases: a script passing
  `--reckoner-preset=hard` now stops with an error that lists the new ones.
- **`--help` calls it a preset for the Reckoner, not a difficulty.**
- **`--demo` seats Reckoner Gamma, LowRisk, Cyborg and Reckoner Beta** — the same four bots as
  2.4.0, under their new names.

## 2.4.0

**A new bot: the Cyborg.** Engine 4.3.0 added `CyborgStrategy`, a rule-based player that remembers
the whole round — every card played, every bid, every void a seat has shown — and plays to hit its
bid. It is now on the setup menu, in the quick game and in the demo. By the engine's tournament
tests it sits between the two strategies it was built to be measured against: at four players it
scores about 14 points a game more than LowRisk and about 15 fewer than the Reckoner's Medium
preset.

Requires **engine 4.3.0**, the first release with the Cyborg.

There is no new flag. The Cyborg has one strength and draws no random numbers, so there is no
preset to pick and nothing for `--seed` to hand it — a seeded game replays it exactly as it is.
Its `CyborgKnobs` stay unexposed: the engine documents them as development tuning, not a
difficulty dial.

### Added

- **"Cyborg" on the "How should … play?" menu**, as option 5, between "Ducking tricks" and the
  Reckoner presets, which move down one to 6–9.

### Changed

- **The quick game seats the Reckoner, the Cyborg and LowRisk.** It was the Reckoner, LowRisk and
  Ducking.
- **`--demo` seats the Cyborg in Ducking's place**: Reckoner Hard, LowRisk, Cyborg and Reckoner
  Medium, which puts the Cyborg beside the two strategies the engine measures it against. A
  `--demo --seed=N` transcript saved before this release will not match one made after it.
- **Ducking is in neither default line-up now.** It is still on the menu.
- **A bot level the client has no seat for now stops the game at setup**, rather than quietly
  seating a random-card bot under its name. The menu's labels and its levels are also checked
  against each other at compile time, so the two cannot drift apart.

## 2.3.0

**The Reckoner joins the table.** Engine 4.2.0's `ReckonerStrategy` is a bot that remembers the
round and, from its Medium preset up, samples the hands it cannot see to price each card. It comes
in four presets — Easy, Medium, Hard and Brutal — and the setup menu offers all four.

Needs the engine's Reckoner, which was released in **engine 4.2.0**. The 2.3.0 release itself was
built against the untagged engine commit that merged it; the pin moved to the 4.2.0 tag
afterwards, with no change to this client.

### Added

- **Four Reckoner entries on the "How should … play?" menu** — Reckoner (Easy), (Medium), (Hard)
  and (Brutal) — after "Ducking tricks".
- **`--reckoner-preset=<easy|medium|hard|brutal>`** picks the preset for the quick game's
  Reckoner, which has no menu to ask. The default is `hard`. A seat chosen from the menu keeps the
  preset it was given there.
- **`--seed` reaches the Reckoner too.** Its deal sampler draws random numbers, so a seeded game
  seeds each Reckoner as well, offset per seat as `RandomCardStrategy` is.

### Changed

- **The quick game seats the Reckoner, LowRisk and Ducking.** It was LowRisk, Ducking and
  FirstCard.
- **`--demo` seats Reckoner Hard, LowRisk, Ducking and Reckoner Medium.** It was LowRisk,
  Ducking, FirstCard and Random.

## 2.2.0

**The header is a table, and it keeps time.** The one-line header above the seat table is now two
centred rows, captions over values, for the round, the cards dealt, the game type, the trump and
the time elapsed. The section rules below it are narrowed to the seat table's width rather than
stretching to 78 columns.

Requires **engine 4.1.0**, as 2.1.0 did.

### Added

- **Elapsed time**, in whole minutes since the game started. It is wall-clock time kept by this
  client, since the engine has no clock of its own — a pause over a bid counts, because the player
  sat through it.

### Changed

- **The header is redesigned** as a two-row table, as above.

## 2.1.0

**A drawn game no longer has one winner.** The result screen read the first row of the standings
and announced it, so a game two seats finished level on said one of them had won — and numbered the
other second. Romanian Whist has no tie-breaker, so both of those were wrong.

Requires **engine 4.1.0**, which is what decides this now: `Standing::place` ranks the table with
ties sharing a place, and `GameEngine::getWinners()` returns every seat on the top score. This
client renders that answer rather than working one out for itself.

### Fixed

- **Tied players share a place.** Places come from `Standing::place`, so a table finishing 47, 47,
  30, 30 reads 1, 1, 3, 3 rather than 1, 2, 3, 4. A tie for first consumes second, so the row below
  it is third.
- **Every winner is highlighted**, not just the top row.
- **The closing line names all of them**: "Ana and Bogdan tie for first with 47 points.", or
  "Ana, Bogdan and Dan tie for first…" for three. A single winner still reads "Ana wins with 47
  points."

### Added

- `tests/RendererTests.cpp` — the announcement wording, which is the part of the result screen that
  is pure text and so the part a test can hold still.

## 2.0.0

**The client stopped driving the game.** In 1.x `TerminalRomanianWhist` owned the game loop —
it shuffled, dealt, walked the table collecting bids, resolved each trick, tracked who had won
what, and told the engine when to score. Roughly 190 lines of it, most of them game rules living
in a UI.

Engine 4.0.0 moved that loop into `GameEngine::run()`. This client is now an `IGameObserver`: it
registers, calls `run()`, and draws each frame from a callback. `loop()`,
`playCurrentRoundTricks()`, `markCurrentlyWinning()`, `seatOf()`, the `openingSeat` member and
the shadow `tricksWon` vector are all gone, and nothing in this repo decides a rule any more.

That is an internal change — no flag was removed and no prompt reworded — but it is the whole
program, so it gets the major.

### Added

- **`--seed=<n>`** — replays the same deal and the same bot choices. `--demo --no-animate
  --seed=N` prints an identical transcript every run, which is what makes a rendering change
  reviewable as a `diff`. It feeds the engine's deal and, offset per seat, each bot's
  `RandomCardStrategy`.
- **Forehead and Hidden rounds are drawn.** Your own card is hidden while you bid; in a Forehead
  round every other seat's hand is shown by name, in a Hidden round nothing is. Who may see what
  is asked of `GameEngine::canSeeHand()` per seat rather than decided here, so this client and any
  other cannot disagree about the rule.

### Changed

- **Scores differ from 1.x.** Forehead and Hidden rounds were in the schedule but played as
  ordinary rounds; they are now bid blind. This is the specified rules arriving, not a change of
  behaviour for its own sake.
- Requires **engine 4.x**. The submodule is pinned, so this only matters if you move the pin.

### Removed

- **A spectated game can no longer be set up with a single bot.** The "How many bots?" menu now
  starts at 2 when you are watching rather than playing, so the options are renumbered on that
  one prompt. A one-bot spectated game is a one-player game, which the engine rejects outright
  (2–6 seats), so this removes a setup that had stopped being playable rather than a working one.

## 1.4.1 and earlier

See the git history and the release tags.
