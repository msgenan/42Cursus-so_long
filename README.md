# so_long

A small 2D game in C, drawn with [MiniLibX](https://github.com/42Paris/minilibx-linux). Collect everything on the map, then reach the exit in as few moves as you can.

A 42 project by [@msgenan](https://github.com/msgenan).

<p align="center">
  <img src="docs/so_long.png" width="800" alt="The whole map seen from above: walls, the player, collectibles in small rooms and the exit">
</p>

## What is in it

- Maps are plain text files, so a new level needs no code
- Each map is checked before the window opens, including whether everything on it can be reached
- The exit opens only when every collectible is taken
- Every move is counted and printed in the terminal

## Run it

**Linux**

```sh
sudo apt install gcc make git libx11-dev libxext-dev libbsd-dev
git clone https://github.com/msgenan/42Cursus-so_long.git
cd 42Cursus-so_long
make
./so_long map.ber
```

The first `make` also downloads MiniLibX, [ft_printf](https://github.com/msgenan/42Cursus-ft_printf) and [get_next_line](https://github.com/msgenan/42Cursus-get_next_line). Start the game from the repository folder: the textures are loaded from `./src/textures`.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` or the arrow keys | Move |
| `Esc` | Quit |

## Maps

A map is a `.ber` file:

```
1111111
1P0C001
1000001
1C000E1
1111111
```

| Character | Meaning |
|---|---|
| `1` | Wall |
| `0` | Floor |
| `P` | Player start, exactly one |
| `C` | Collectible, at least one |
| `E` | Exit, exactly one |

The game refuses a map that is not a rectangle, is not closed by walls, uses another character, or has something the player cannot reach.

## How it works

1. The map is read with `get_next_line`: once to count the lines, then into two copies, one to play on and one to test.
2. A flood fill starts at the player on the test copy and marks every cell it can walk to. If a collectible or a floor cell stays unmarked, or the exit has walls on all four sides, the map is refused.
3. Each cell is a 64 by 64 pixel image. A key press updates the map, and the window is drawn again from it.

## Code

```
src/check_map.c     reading the map and checking its shape and characters
src/flood_fill.c    checking that everything can be reached
src/parse_map.c     window, textures and drawing
src/key_press.c     movement and the end of the game
src/utils.c         errors and cleanup
```
