# sAimlabs

A simple aim trainer built in [Processing](https://processing.org/). Click the targets as fast as you can before time runs out.

## How It Works

- A target spawns at a random position on a 500x500 canvas
- Click a target to score a point and spawn the next one (targets always move at least 100px away)
- You have **~16 seconds** (1000 frames at 60fps) to score as many hits as possible
- After the timer ends, a scoreboard overlay shows your score with a replay button
- A sound plays on... well, it's wired up to `sound.wav`

## Files

| File | Description |
|---|---|
| `aimlabs_beta.pde` | Main sketch — setup, draw loop, timer, score |
| `ball.pde` | Target class — random placement, hit detection |
| `Scoreboard.pde` | End-screen overlay with score display and replay button |
| `sound.wav` | Click sound effect |

## Requirements

- [Processing 4](https://processing.org/download) with the **Sound** library installed
  - In Processing: `Sketch → Import Library → Manage Libraries → search "Sound"`

## Running

1. Open the `sAimlabs` folder in Processing
2. Hit the **Run** button (or `Ctrl+R` / `Cmd+R`)
