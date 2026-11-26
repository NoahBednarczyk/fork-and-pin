# Fork & Pin

A free chess training game that runs entirely in the browser.

- **Opening courses**: 14 openings and 42 lines. Learn each line with arrows and explanations, then drill it from memory on a spaced-repetition schedule.
- **Puzzles**: about 1,800 puzzles from real games, sorted by rating and tactical theme. Includes Puzzle Rush and a daily puzzle.
- **Play**: bots from beginner up to full-strength Stockfish 17.1. Coach mode warns you before a blunder.
- **Analyze**: a free board where you can play both sides. It shows the most popular moves from real rated games, Stockfish's top lines and a tactics radar.
- **Game review**: Stockfish rates every move (best, book, inaccuracy, mistake, blunder and so on), works out each side's accuracy, draws an evaluation graph, and lets you retry your mistakes.
- **Extra modes**: Star Hunt (learn how the pieces move) and Endgame Gym (practice basic mates).
- **Rewards**: XP, levels, streaks, daily quests, badges and board themes.

This is a static site with no build step. To run it locally:

```
python3 -m http.server
```

## Credits and licenses
- Engine: [Stockfish 17.1](https://stockfishchess.org) via [stockfish.js](https://github.com/nmrugg/stockfish.js), GPLv3 (see `engine/COPYING.txt`).
- Puzzles, game statistics and opening names: the [Lichess open databases](https://database.lichess.org) and [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings), CC0.
- Chess pieces: Colin M.L. Burnett's set, CC BY-SA 3.0.
- Move logic: [chess.js](https://github.com/jhlywa/chess.js) 0.10.3, BSD-2-Clause.
