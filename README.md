# Dish Attack!

<p align="center">
  <a href="https://martycook.github.io/DishAttack/"><img src="assets/play-button.svg" alt="Play Dish Attack! now in your browser" width="400"></a>
</p>

<p align="center">Works on computers and phones. Nothing to install.</p>

Version 1.0

Load the dishwasher before the clock runs out. Fit every dirty dish into the rack and press **START** in time, or the machine explodes.

![The opening screen](screenshots/title.jpg)

## Playing the game

[Play it online](https://martycook.github.io/DishAttack/), or download `dish-attack.html` and open it. The fonts come from Google Fonts, so without an internet connection the game uses your computer's own fonts.

| To do this | Mouse or touch | Keyboard |
|---|---|---|
| Place a dish | Drag it from the counter into the rack | |
| Turn a dish | Click or tap it | **R** |
| Take a dish out | Drag it back to the counter | |
| Pause or resume | **Pause** button, then **Resume** | **P** or **Esc** pauses |

Pausing covers the dishes and stops the clock. You can close the game and resume later in the same browser.

Every start, retry and replay deals a new load, and every load has a solution.

## Levels

Levels unlock in order. You can go back and replay earlier ones.

| Level | Rack | Dishes | Time | What's new |
|---|---|---|---|---|
| 1. Breakfast rush | 6 × 6 | 10 | 0:45 | Turning dishes to fit |
| 2. Baking day | 7 × 7 | 13 | 0:55 | Rolling pins, tongs and corner trays |
| 3. Bent prongs | 8 × 7 | 16 | 1:10 | Damaged squares to fit around |
| 4. Spray arm | 8 × 8 | 19 | 1:20 | Blocked middle and corners |
| 5. Kitchen cat | 9 × 8 | 22 | 1:35 | A cat that naps in the rack |
| 6. Holiday feast | 10 × 8 | 25 | 1:50 | No spare squares |
| 7. Mouse in the house | 10 × 9 | 27 | 2:15 | A mouse that steals dishes |
| 8. Cat and mouse | 10 × 9 | 29 | 2:30 | Both at once |

### The cat

The cat takes up a square and moves around. Tap it to shoo it somewhere else.

![Level 5, with the cat in the rack](screenshots/cat.jpg)

### The mouse

The mouse drags a dish back to the counter. Tap him while he is creeping in to scare him off. Once he has a dish, it is too late. He stays away for the last 8 seconds.

![Level 7, with the mouse making off with a dish](screenshots/mouse.jpg)

## Winning and losing

Load everything, press **START** in time, and you get to watch your victory dance.

![The win screen](screenshots/win.jpg)

Run out of time and you wear the washing-up. No points are awarded, even if every dish was loaded.

![The explosion screen](screenshots/explosion.jpg)

## Scoring

| Points for | Amount |
|---|---|
| Clearing a level | 100 × the level number |
| Time to spare | 10 for each second left |
| No pause | 100 if you never press pause |
| Winning streak | 100 for each extra win in a row, up to 500 |

A streak ends if the dishwasher explodes, you use **Auto Solve**, or you abandon a level part way.

Your total is the sum of your best score on each level. **Best scores**, on the opening screen, shows your best points and fastest time for each one.

## Other features

- **Auto Solve** loads the rack for you. It earns no points and doesn't unlock the next level.
- **Music** speeds up as time runs out. It moves up a half step at halfway and again at 10 seconds.
- **Settings** (the gear) sets music and sound effect volume separately. **Sound** at the top turns everything off.
- **About** (the ?) shows the version and copyright.

## On a phone

During a level the counter stays at the bottom of the screen. Swipe sideways to look through the dishes, and drag upward to pick one up.

<img src="screenshots/phone.jpg" alt="The game on a phone" width="320">

## Saved progress

Scores, unlocked levels, settings and a paused game are stored in your browser. They don't move between browsers or devices, and clearing the browser's site data erases them.

## Files

| File | What it is |
|---|---|
| `dish-attack.html` | The whole game: page, artwork and sound |
| `index.html` | Sends the web address to the game |
| `assets/` | The Play Now! button |
| `screenshots/` | The pictures in this README |
| `LICENSE` | The MIT license |

## License

Copyright © 2026 Martin Cook. Released under the [MIT License](LICENSE).
