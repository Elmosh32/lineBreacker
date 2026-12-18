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
![lb](https://github.com/Elmosh32/lineBreacker/assets/61812199/be88eeb8-7457-45ad-b997-e2d15c0ce240)
![Screenshot from 2023-07-12 21-01-57](https://github.com/Elmosh32/lineBreacker/assets/61812199/8b657a1a-ac1e-41de-b28d-3fe1923ac3ef)
![Screenshot from 2023-07-12 21-01-52](https://github.com/Elmosh32/lineBreacker/assets/61812199/8cb322a9-03f2-446a-9c6b-236d506b339b)
![Screenshot from 2023-07-12 21-01-46](https://github.com/Elmosh32/lineBreacker/assets/61812199/039be4dc-5888-4033-acdb-897c87ef9302)
![Screenshot from 2023-07-12 21-01-27](https://github.com/Elmosh32/lineBreacker/assets/61812199/9e8f2ca5-41f6-4bde-9701-ffedbee3eca0)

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
