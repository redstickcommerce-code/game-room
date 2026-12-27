# Game Room

Classic games for phone and iPad, played in the browser. Open `index.html` to get the game-select screen. Swipe (or use the arrows or arrow keys) to browse the covers, then tap **Play**.

## Games

| Game | Players | Notes |
| --- | --- | --- |
| Checkers | 2, or vs Computer (Easy / Medium / Hard) | Forced captures, multi-jumps, kings, undo, hints |
| Backgammon | 2, or vs Computer (Easy / Medium / Hard) | Full rules: bar, bearing off, doubles, must-use-both-dice rule, gammons and backgammons, match score. No doubling cube yet. |
| Hot Dice | 1–6, any mix of people, computer and **online** players | Push-your-luck dice |
| Mancala | 2, or vs Computer | Kalah rules |
| Dots & Boxes | 2, or vs Computer (Easy / Medium / Hard) | 3×3, 5×5 or 7×7 boards |
| Dominoes | 2, or vs Computer (Easy / Medium / Hard) | All Fives: double-six set with a spinner, scoring on multiples of 5, played to 100, 150 or 200 |
| Chess | 2, or vs Computer (Easy / Medium / Hard) | Full rules: castling, en passant, promotion and every draw. Hard is capped at roughly 1500 strength |
| Slide & Bump | 2–4, any mix of people, computer (Easy / Medium / Hard) and **online** players | Card-driven pawn race: slides, bumps, a split 7, backward 4, swap on 11 |
| Cribbage | 2, or vs Computer (Easy / Medium / Hard) | Full rules: crib, starter and his heels, pegging with go and last card, the show with nobs and flushes. Play to 121 or 61, with skunks |
| Gin Rummy | 2, or vs Computer (Easy / Medium / Hard) | Upcard offer, knocking at 10, gin bonus, lay-offs, undercuts, dead hands; play to 100, 150 or 250 with game, box and shutout bonuses |
| Yacht | 1–4, any mix of people, computer (Easy / Medium / Hard) and **online** players | Five-dice scorecard game: upper bonus, extra-Yacht bonus and joker rule |
| Shut the Board | 1–4, any mix of people, computer (Easy / Medium / Hard) and **online** players | Two dice shut the numbers 1–9; lowest total left open over 1, 3 or 5 rounds wins. Optional one-die rule once 7, 8 and 9 are shut |
| Last Card | 2–4, any mix of people, computer (Easy / Medium / Hard) and **online** players | Colour-matching shedding game: Skip, Reverse, +2, Wild and Wild +4, the last-card call, one round or play to 250 / 500 |
| Snakes & Ladders | 2–4, any mix of people, computer and **online** players | Pure-luck race to 100: 7 ladders, 9 snakes; bounce-back, exact-roll or any-roll finish, optional extra roll on a 6. First game with online play |

Each game saves the game in progress to the browser, so closing the tab doesn't lose it.

## Online play

Snakes & Ladders, Hot Dice, Slide & Bump, Yacht, Last Card and Shut the Board can be played with people on other devices. In setup, choose **Online**: the first seat is you on this device, and each other seat is an online player or the computer. Press **Create online game** and send the 5-letter code or the share link. Others open the link (or type the code under *Join an online game*) and type their name; in Yacht, Last Card, Shut the Board, Snakes & Ladders and Slide & Bump the name box is in the waiting room, and the host types theirs in setup. Each device remembers its player's name for every game. People playing on the same device can also be named in setup. If someone doesn't turn up, the host can start anyway and the computer takes the empty seat. The host's browser runs the game and guests send their moves to it. If an online player drops out, the computer plays for them until they reopen the page, and they rejoin their seat automatically. During an online game the **New** button becomes **Quit**: a guest who quits leaves and the computer takes over their seat; the host who quits ends the game for everyone.

It runs on [Supabase Realtime](https://supabase.com/docs/guides/realtime) (broadcast and presence on public channels, no database tables), from the `game-room` project. The project URL and publishable key are in `assets/online.js`; the key is meant to be public. Room codes are hard to guess but not secret, so anyone with a code can watch or join an open seat.

To add online play to another game, load `assets/online.js` and follow the pattern in `games/snakes`, `games/hotdice` or `games/slide`: the host owns the state, guests send actions, and the host broadcasts the state after each change (Snakes & Ladders sends the roll first so guests can replay the move; Hot Dice tags each state with what happened, such as a roll, bust or bank; Slide & Bump sends the index of the chosen move, since every device can work out the same move list from the board and the card; Yacht sends holds, rolls and the chosen box, with holds sent straight away so quick taps aren't lost). Last Card is the pattern for games with secret hands: the host sends each guest its own view of the state, with every other hand and the deck order masked, plus one fully masked copy for spectators.

## Structure

```
index.html              game-select carousel (the game list lives in the GAMES array near the bottom)
assets/kit.css, kit.js  shared look and helpers (buttons, dialogs, sounds, confetti) used by the newer games
assets/online.js        online rooms over Supabase Realtime (used by Snakes & Ladders, Hot Dice, Slide & Bump, Yacht, Last Card and Shut the Board)
assets/covers/*.svg     300×400 cover art for the carousel
games/<id>/index.html   one self-contained page per game
```

Plain HTML, CSS and JavaScript. There's no build step and nothing to install.

## Adding a game

1. Create `games/<id>/index.html`. Link `../../assets/kit.css` and `../../assets/kit.js` if you want the shared look, and add a `← Games` link to `../../index.html`.
2. Add a 300×400 cover at `assets/covers/<id>.svg` (or `.png`, then update the `img` path in `index.html`).
3. Add an entry to the `GAMES` array in `index.html`, with a title, theme colours, chips and a blurb.

## Running it

- **Locally:** run `python3 -m http.server` in this folder and open http://localhost:8000. Opening the files directly also works.
- **Online:** turn on GitHub Pages for the repo (Settings → Pages → deploy from the `main` branch, root folder). On an iPad, open the site in Safari and use **Share → Add to Home Screen** to get a full-screen, app-like icon.
