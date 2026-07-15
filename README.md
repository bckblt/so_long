# so_long

A 2D tile-based game written in C using the MiniLibX graphics library. The player navigates a map, collects all collectibles, and reaches the exit — all within a limited number of moves.

## About

`so_long` is a 42 School project that serves as an introduction to graphics programming and game logic in C. It focuses on:

- Parsing and validating a custom map format (`.ber`)
- Rendering the map, player, collectibles, and exit using MiniLibX
- Handling keyboard input to move the player
- Tracking and displaying the move counter
- Detecting win conditions (all collectibles gathered + player reaches exit)
- Proper memory management and clean exit handling (including the window "close" event)

The project also reuses two previously built 42 libraries — `get_next_line` (for reading map files line by line) and `ft_printf` (for formatted output) — included as subdirectories.

## Project structure

| Path | Description |
|---|---|
| `so_long.c` / `so_long.h` | Entry point and main struct/type definitions |
| `game_start.c` | Game initialization — window, image, and MiniLibX setup |
| `game_utils.c` | Helper functions used during gameplay (rendering, input handling) |
| `map_cfg.c` | Map configuration and parsing logic |
| `map_ctl.c` | Map validation and control (checking walls, collectibles, exit reachability) |
| `ctl_utils.c` | Additional control/validation helper functions |
| `utils.c` | General utility functions |
| `maps/` | Sample map files used to test the game |
| `textures/` | Sprite/texture assets used for rendering |
| `minilibx-linux/` | MiniLibX graphics library (Linux version) |
| `get_next_line/` | Custom `get_next_line` implementation, used to parse map files |
| `ft_printf/` | Custom `printf` implementation |
| `Makefile` | Build rules for the project |

## Compilation

```bash
make        # builds the so_long executable
make clean  # removes object files
make fclean # removes object files and the executable
make re     # rebuilds everything from scratch
```

## Usage

```bash
./so_long maps/map.ber
```

Controls:
- Arrow keys / WASD — move the player
- ESC or window close button — exit the game

## Map format

Maps are plain text files (`.ber`) using the following characters:

| Character | Meaning |
|---|---|
| `0` | Empty walkable tile |
| `1` | Wall |
| `C` | Collectible |
| `E` | Exit |
| `P` | Player starting position |

A valid map must be rectangular, fully enclosed by walls, and contain exactly one player, at least one collectible, and one exit, with a valid path connecting them.

## Resources

While building and debugging this project, the following resources were especially helpful:

- **[Bash Reference Manual / GNU User Manuals](https://www.gnu.org/software/bash/manual/)** — used for understanding shell scripting, exit codes, and process handling relevant to the Makefile and MiniLibX build steps.
- **[Stack Overflow](https://stackoverflow.com/)** — used to troubleshoot MiniLibX setup and X11 dependency issues, memory leaks, image loading, and keyboard/event-hook handling.

## Author

[bckblt](https://github.com/bckblt) — 42 School
