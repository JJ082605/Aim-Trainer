<div align="center">

# Aim Trainer

**A small aim trainer sketch written in Processing.**

![Processing](https://img.shields.io/badge/Processing_4-006699?style=for-the-badge&logo=processingfoundation&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

</div>

---

Aim Trainer (originally *sAimlabs*) is an early aim-training game I made in [Processing](https://processing.org/), loosely based on Aim Lab. A target appears somewhere on the screen, you move onto it, and it jumps to a new spot. A countdown runs at the top of the screen, and when it hits zero a scoreboard overlay with a replay button appears.

> **Status:** work in progress. The sketch does not compile yet (see [Known issues](#-known-issues)), and some pieces, like scoring and the sound effect, are set up but not wired in.

## ✨ Features

- 🎯 **Moving target:** a circle spawns at a random spot inside a 500×500 canvas and always jumps at least 100 px away from where it was
- ⏱️ **Countdown:** a 1000-frame timer at 60 fps (about 16 seconds) shown on screen
- 🧮 **Score display:** current score drawn at the top of the screen
- 🏁 **Scoreboard:** a semi-transparent end-screen panel with the score and a replay button that lights up on hover
- 🔊 **Sound:** `sound.wav` is loaded with the Processing Sound library

## ⚙️ How it works

```
 setup()  ── 500×500 canvas, 60 fps, load sound.wav, create ball + Scoreboard
    │
 draw()   ── every frame
    ├── timer > 0 ──▶ ball.show()      draw the target
    │                 ball.checkhit()  cursor on target? ──▶ ball.reset() to a new spot
    │                 draw score + timer, timer -= 1
    │
    └── timer <= 0 ─▶ Scoreboard.show(score)
                      replay button clicked? ──▶ score = 0, timer = 1000
```

## 🚀 Getting started

1. Install [Processing 4](https://processing.org/download).
2. Install the **Sound** library: `Sketch → Import Library → Manage Libraries…`, search for "Sound" and install it.
3. Clone the repo into a folder named `aimlabs_beta` (Processing needs the sketch folder to match the main `.pde` file name):
   ```bash
   git clone https://github.com/JJ082605/Aim-Trainer.git aimlabs_beta
   ```
4. Open `aimlabs_beta/aimlabs_beta.pde` in Processing and press **Run** (`Ctrl+R` / `Cmd+R`).

## 🐛 Known issues

These are in the current code and stop the sketch from running as intended:

- `aimlabs_beta.pde` is missing a semicolon after `b = new ball(16)`.
- `setup()` assigns `x`, `y` and `s`, and `ball.checkhit()` uses `s`, but these are never declared as globals.
- `sb.clickBtn` is used like a field, but it is a method (`clickBtn()`).
- The score is never increased when the target is hit, and the loaded sound is never played.
- A "hit" only checks whether the cursor is over the target, not whether the mouse was clicked.

## 📁 Project layout

```
aimlabs_beta/
├── aimlabs_beta.pde   # Main sketch: setup, draw loop, timer and score
├── ball.pde           # ball class: random placement, drawing, hit check
├── Scoreboard.pde     # End-screen overlay with score and replay button
└── sound.wav          # Sound effect loaded at startup
```
