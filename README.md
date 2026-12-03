# Slot machine

A 3×3 slot machine in the browser, written in JavaScript.

Play it here: https://sahziko.github.io/slot-machinejs/

## How to play

1. Deposit some money.
2. Choose how many lines to bet on (1 to 3).
3. Enter a bet per line. The total bet cannot exceed your balance.
4. Spin. Each line where all three symbols match pays your bet times that symbol's multiplier.

| Symbol | Reel count | Multiplier |
| --- | --- | --- |
| 🍌 | 2 | ×5 |
| 🍋 | 5 | ×3 |
| 🍒 | 4 | ×2 |
| 🍇 | 6 | ×1 |

Rarer symbols pay more. Each reel is filled by drawing at random from a pool with those counts.

## Files

- `projectIdea.js`: my first pass at the logic, written as a console program with comments on each step
- `script.js`: the same logic wired up to the page
- `index.html`, `styles.css`: the interface

To run it locally, open `index.html` in a browser.
