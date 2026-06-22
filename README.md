# ⚡ Word Blitz

A fast-paced typing game built with vanilla HTML, CSS, and JavaScript. Words appear one by one — type each one and press **Space** or **Enter** to score before they pile up. Miss 3 and it's game over.

## How to play

- Words spawn in the track and highlight purple when active
- Type the active word and hit **Space** or **Enter** to score
- Chain correct words for a **combo multiplier** (bonus points at 3x+)
- Miss a word or let 5 pile up and you lose a life (3 lives total)
- Words spawn faster as the clock runs down
- Score as many points as you can in **60 seconds**

## Running locally

No build step needed — just open the file:

```bash
open index.html
```

Or serve it with Python:

```bash
python3 -m http.server 3456
```

Then visit `http://localhost:3456`.

## Features

- 100-word shuffled pool with difficulty ramping over time
- Combo system with on-screen flash notifications
- Post-game stats: score, words typed, words missed, WPM
- Shake animation on wrong input, slide-in animation on word spawn
- Pure vanilla JS — zero dependencies
