# LineBreaker (Brick Breaker Game & Engine)

A 2D Brick Breaker game implemented in **C++**, featuring an object-oriented game engine, collision physics, multiple local and online levels, audio/visual assets, a persistent leaderboard, and a **multithreaded client-server multiplayer mode**.

<p align="center">
  <img src="break_line.png" alt="LineBreaker Gameplay" width="700" />
</p>

## Features

- **Core Game Engine**: Object-oriented design separating game entities (`ball`, `paddle`, `brick`, `rectangle`, `collision`), rendering (`canvas`), and resource management (`resourceManager`).
- **Multiple Levels**: Includes 3 single-player levels (`levels/level1_bricks.txt` – `level3_bricks.txt`) and 3 online multiplayer levels (`levels/online_level1_bricks.txt` – `online_level3_bricks.txt`).
- **Multiplayer Mode**: Client-server architecture under `src/multiplayer/` and `inc/multiplayer/` supporting concurrent players using custom thread-safe data structures (`doubleBuffer`, `safeHashMap`, `safePriorityQueue`, `safeQueue`, `semaphore`) and a `threadPoolExecuter`.
- **Audio & Visuals**: Bundled fonts (`font/`), textures/icons (`images/`), and sound effects (`sounds/`), with mute/sound toggle support.
- **Leaderboard**: Local score tracking stored in `leaderboard/leaderboard.txt`.

## Screenshots & Assets

| Game Screen | HUD & Icons | Bricks & Ball |
| :---: | :---: | :---: |
| ![Game Screen](images/game4.jpg) | ![Heart](images/heart.png) ![Sound](images/sound.png) ![Mute](images/mute.png) | ![Ball](images/ball.png) ![Brick](images/brick1.jpg) ![Brick 2](images/brick2.jpeg) |

## Project Structure

```text
lineBreacker-main/
├── inc/                    # Header files (core engine & game entities)
│   ├── inl/                # Inline template implementations (thread-safe structures)
│   └── multiplayer/        # Multiplayer networking & concurrency headers
├── src/                    # C++ source files
│   └── multiplayer/        # Client, server, game & player managers
├── levels/                 # Level layout definitions (single-player & online)
├── images/                 # Sprites, bricks, ball, hearts, and UI icons
├── sounds/                 # Sound effects and background audio (.wav)
├── font/                   # TTF fonts and license files
├── leaderboard/            # Persistent high scores (leaderboard.txt)
└── tests/                  # Makefile and unit test entry point (utest.cpp)
