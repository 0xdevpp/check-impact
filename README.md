**English** · [Italiano](README.it.md)

# Check Impact

**Clean 2D chess with the impact of an arcade fighting game.** Free demo for Windows.

### [Download the demo for Windows](https://github.com/0xdevpp/check-impact/releases/latest/download/CheckImpact-demo-windows.zip)

115 MB, 64-bit Windows 10/11, nothing to install. In English, Italian, German and French.

![A match against the bot](partita.png)

| Checkmate | Fork | Menu |
|---|---|---|
| ![Checkmate](scacco-matto.png) | ![Fork](forchetta.png) | ![Menu](menu.png) |

### Game Review with Stockfish
![Game Review](game-review.png)

Accuracy of both players, advantage graph, a grade for every move, and the best move as a green arrow.

## How to run it
1. Extract the whole zip into a folder with a short path, for example `C:\Games\CheckImpact`.
2. Open `CheckImpact.exe`.
3. The game starts in English. To change the language, open **SETTINGS**.

The game has no digital signature, so Windows may show a SmartScreen warning. If you downloaded it from this page,
choose **More info** and then **Run anyway**.

## What is in the demo
- **Vs Bot**, from beginner to grandmaster.
- **Online**: create a room and send the 5-letter code to a friend anywhere, or play a quick match. Nothing to set up.
- **Your name and ELO**: you start at 400, and after 3 placement games the game works out your real rating. Friends see it online.
- **Titles** to show next to your name: silver **GM** at 2500 ELO, and a secret one for those who finish the story.
- **Story**: 5 bosses with special rules.
- **2 players** on the same computer.
- Freeze frames, slow motion, cracks and callouts for captures, checks, forks and pins.
- **Game Review** after every game, with Stockfish 19 included.
- **Arrows and marked squares** with the right mouse button.
- **Take back** allowed or forbidden: you choose before the game.
- **Language**, **screen** (full, window or borderless) and **effects** (full, reduced or none) in Settings.
- A verdict on each of your moves: `!!` `!` `?!` `?` `??`

Online moves travel through a free public message service (MQTT): your name and moves are not private.

## Controls
- **Move**: click or drag. During your opponent's turn you can queue a move: right click cancels it.
- **Arrows**: drag with the right button. Right click a square to mark it. The same gesture removes them, a left click removes them all. Shift, Ctrl and Alt change the color.
- **Game Review**: arrow keys, buttons, or click the moves or the graph.

## Credits
- Pieces: art from another game, used with its author's permission.
- Font, effects and sounds: original, made for Check Impact.
- [Stockfish 19](https://stockfishchess.org), a free engine under the GPL-3.0 license: included unmodified, with its license and authors in its folder ([source code](https://github.com/official-stockfish/Stockfish/tree/sf_19)).
- Made with Unity 6. Fallback characters: Liberation Sans (SIL Open Font License).

This page holds only the demo, not the source code.
