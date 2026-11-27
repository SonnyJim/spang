# spang
Space Invaders crossed with Pang crossed with Robotron. Trying to target a Pi Zero because optimisation is fun.

Left and right arrow keys to move, 'Ctrl' to shoot. 'Space' to smart bomb, one per game, refreshed every 4 levels. Press 'M' to mute music, 'P' to pause.

## Build

The project uses CMake and requires a C compiler, CMake, pkg-config, zlib, and the SDL2 development libraries for SDL2, SDL2_image, SDL2_mixer, SDL2_ttf, and SDL2_net.

Configure and build both the game and score server from the repository root:

```sh
cmake -S . -B build
cmake --build build
```

Run the game from the repository root so it can find its assets under `data/`:

```sh
./build/spang
```

The score server is built as `build/spang_srv`.
