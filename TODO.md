# TODO

Gaps between the app and the official Skull King rulebook (Grandpa Beck's Games, 2024 edition), found during a rules review.

## 🔴 Blocking bugs (valid rounds can't be entered)

- [ ] **Kraken breaks the trick-total check.** The Kraken destroys a trick, so total tricks won = round number − 1. `validateRoundInput` (`src/game/game.ts`) requires the total to equal the round number exactly, so a valid entry is rejected.
  - Fix: allow a total of round number or round number − 1 (only one Kraken in the deck), e.g. via a "Kraken played this round" toggle.
- [ ] **Two-player games can't be scored.** In two-player games a third hand ("Graybeard's ghost") also wins tricks, so the two real players' tricks can add up to less than the round number. The trick-total check blocks this, even though `MIN_PLAYERS = 2`.
  - Fix: skip or relax the trick-total check for 2-player games, or add a Graybeard tricks field.

## 🟠 Itemized bonus points

Right now each player has one free-form "Bonus" number (`bonusByPlayerId`). Players add up the bonus cards in their heads, and nothing checks the totals.

- [ ] Replace the single Bonus field with a +/- counter for each bonus type, capped at the maximum per round:

  | Bonus | Points | Max per round |
  |---|---|---|
  | Coloured 14 (green, purple, yellow) | +10 each | 3 |
  | Black 14 (trump) | +20 | 1 |
  | Mermaid taken by a Pirate | +20 each | 2 |
  | Pirate taken by the Skull King | +30 each | 5 (6 with the Tigress played as a Pirate) |
  | Skull King taken by a Mermaid | +40 | 1 |
  | Loot alliance (advanced) | +20 each | 2 |

- [ ] Calculate the bonus total from the counters. As now, it only counts if the bid is exact.
- [ ] Store the breakdown on `Round` (e.g. `bonusDetailsByPlayerId`) so it can be shown and edited later.
- [ ] Check limits across all players for the round. For example, the black 14 and the Skull King can't both be claimed by two different players.
- [ ] Edge cases from the rulebook and FAQ to cover in the UI or help text:
  - A Pirate, the Skull King and a Mermaid in one trick: the Mermaid wins and gets only the +40, not +30 per Pirate.
  - The Tigress counts as a Pirate for bonuses only when played as a Pirate. Played as an Escape, she earns nothing.
  - A trick destroyed by the Kraken gives no bonuses.
  - The Skull King can't capture a Mermaid (Mermaids beat the Skull King), so there's no bonus for that.
- [ ] Add scoring tests for the itemized bonuses.

## 🟠 Rascal of Roatan wager

- [ ] Support the Rascal of Roatan pirate's ability: a player bets 0, 10 or 20 points that they'll make their bid. They win the bet if the bid is exact and lose it if not.
  - Currently impossible: the bonus field can't be negative and is ignored on a missed bid.
  - Fix: add a separate wager field per player (0 / 10 / 20) that's added on an exact bid and subtracted otherwise.

## 🟡 Game rules

- [ ] **Tie-breaker.** The rulebook says to play extra rounds until the tie is broken. The scoreboard currently names whoever sorts first as the winner (`ScoreboardScreen.tsx`). Detect a tie and offer a tie-breaker round.
- [ ] **7–8 players.** The rulebook supports up to 8 players, dealing 8 cards in rounds 9 and 10. Changes needed:
  - Raise `MAX_PLAYERS` to 8.
  - Track **cards dealt** per round separately from the round number.
  - Cap bids and tricks at cards dealt, not the round number.
  - Score a zero bid as 10 × **cards dealt**, as the rulebook says. The code and CLAUDE.md currently use the round number.
- [ ] **Variable card counts** (rulebook p.15). Let players pick a game length, which relies on the cards-dealt change above:
  - Even Keeled: 2, 4, 6, 8, 10
  - Skip to the Brawl: 6, 7, 8, 9, 10
  - Swift-n-Salty Skirmish: 5 rounds of 5
  - Broadside Barrage: 10 rounds of 10
  - Whirlpool: 9, 7, 5, 3, 1
  - Past Your Bedtime: 1 round of 1
- [ ] **Rascal scoring** (alternative scoring method from grandpabecksgames.com, which gives points for *almost* making your bid). Add it as an optional scoring mode. The FAQ already mentions it.

## 🟢 Reference / info screens

- [ ] **Card Counts popup** (`src/components/CardCountsButton.tsx`) lists only the 14 special cards. Add:
  - Suited cards (56): Parrot (green), Pirate Map (purple), Treasure Chest (yellow) and Jolly Roger (black, trump), 1–14 each
  - Advanced cards: Loot (2), Kraken (1), White Whale (1)
  - Optionally, the five named pirates: Rosie D'Laney, Bendt the Bandit, Rascal of Roatan, Juanita Jade, Harry the Giant
- [ ] Update the CLAUDE.md "Scoring Logic" section: a zero bid scores 10 × cards dealt, not 10 × round number. Also fix the stray "separatelyc" typo.

## Already handled (no work needed)

- Base scoring: 20 × tricks for an exact bid, 10 × round for a zero bid, −10 × how far off for a miss
- Bonuses applied only when the bid is exact
- Loot alliance +20 can be entered with the current bonus field
- Harry the Giant's ±1 bid change works by editing the bid
- How tricks are won (suits, trump, special cards) isn't needed, since players enter who won the tricks
