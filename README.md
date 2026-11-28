# Tic Tac Toe (pygame)

A notebook-paper Tic Tac Toe for 2, 3 or 4 players, built with Python and pygame.
The code follows the five parts from the project guide, plus a few extras on top.

## How to run

1. Install Python 3 (3.9 or newer).
2. Install pygame:
   ```
   pip install pygame
   ```
3. Run the game from this folder:
   ```
   python tic_tac_toe.py
   ```

## How to play

- Pick the number of players on the opening screen: click a sticky note or press **2**, **3** or **4**.
  - 2 players → 3 × 3 board (X, O)
  - 3 players → 4 × 4 board (X, O, Triangle)
  - 4 players → 5 × 5 board (X, O, Triangle, Square)
- Take turns clicking empty boxes. **Three in a row wins**: across, down or diagonal, on every board size.
- When someone wins (or the board fills up), the game pauses for 2 seconds and starts the next round. The scores carry over, and the starting player rotates so nobody always goes first.

| Key | What it does |
|---|---|
| Mouse click | Place your mark |
| R | Start a new round (keeps the scores) |
| M | Back to the menu (resets the scores) |
| Esc | Quit |

## Folder layout

```
tic_tac_toe.py      the whole game
images/             paper background, cover, X / O / triangle / square, window icon
sounds/             click, error, win, draw and menu sounds
fonts/              two handwriting fonts (free OFL licence, see the txt files)
```

---

## Code walkthrough

The file is split into the same five parts as the guide, marked with big `PART` comments.

### Part 1: Libraries and global variables

- **Libraries:** `pygame` (as `pg`), `time` (for `time.sleep()` pauses) and `sys` (for `sys.exit()` when the window is closed). `os` is only used to find the images/sounds folder next to the file.
- **Window size:** `width = 520`, `height = 560` for the paper, and `status_height = 100` for the bar at the bottom.
- **`GRID = 420`:** the size of the board in pixels. 420 divides exactly by 3, 4 and 5, so the boxes are 140, 105 or 84 px with nothing left over.
- **Colours:** plain `(R, G, B)` tuples. `HIGHLIGHT` has a 4th number, which is transparency.
- **`MARKS = ["x", "o", "t", "s"]`:** the turn order. `t` is the triangle and `s` is the square.
- **Game state:** `board` (a 2D list, the "multidimensional array" from the guide), `XO` (whose turn it is), `winner`, `draw`, `scores`, `round_number` and so on.
- **Sounds:** `load_sound()` loads each file and `play()` plays it. If the computer has no audio device, the game still runs, just silently.

### Part 2: The game display

- **`pg.display.set_mode((width, height + status_height), 0, 32)`:** the window, with the same three arguments as the guide (size, flags, depth). `set_caption()` sets the title and `set_icon()` sets the little window icon.
- **`pg.image.load()` + `pg.transform.smoothscale()`:** the pictures load at their own size (512 px), so they are resized to fit. `smoothscale` is the same idea as `scale` from the guide; it just blends pixels so shrunk pictures look clean.
- **`scale_marks()`:** resizes X / O / triangle / square to fit one box. It runs every time a new mode starts, because the boxes are smaller on bigger boards. It also makes a faded copy of each mark (`set_alpha(70)`) for the hover preview.
- **`game_initiating_window()`:** the opening screen. It shows the cover and three sticky notes, then waits in its own small `while` loop until someone picks 2, 3 or 4 players. Then it calls `setup_new_game()`.
  - **`make_note()`** draws one sticky note on its own Surface and tilts it with `rotozoom`.
  - **`note_rect()`** gives each note's position, so `collidepoint()` can tell which one was clicked.
- **`setup_new_game(players)`:** sets the board size (`players + 1`), the box size, an empty board, and a fresh scoreboard.
- **`draw_board()`:** redraws the whole paper every frame. It draws the background, the header, the grid lines, the highlighter (if someone won), all the marks, and finally the faint preview under the mouse.
  - **`draw_grid()`** uses `pg.draw.line()` with the five arguments from the guide (screen, colour, start, end, width), plus small circles at the ends to make them round.
  - **`cell_center(row, col)`** holds the coordinate geometry: which pixel is the middle of a box.
- **`draw_status()`:** the 100 px strip at the bottom, as in the guide. The top line says whose turn it is or who won, with that player's mark next to it. The bottom line is the scoreboard.

### Part 3: Main algorithm (win and draw)

- **`check_win()`** collects every possible "line of three" on the board, in four groups:
  - **row-wise:** `(r, c) (r, c+1) (r, c+2)`
  - **column-wise:** `(r, c) (r+1, c) (r+2, c)`
  - **diagonal ↘:** `(r, c) (r+1, c+1) (r+2, c+2)`
  - **diagonal ↙:** `(r, c) (r+1, c-1) (r+2, c-2)`

  On a 3 × 3 board this gives the usual **8** lines, on 4 × 4 there are **24**, and on 5 × 5 there are **48**. For each line, **`three_in_a_row()`** checks whether all three boxes hold the same mark. If one does, that player is the `winner`, their score goes up, and the three boxes are saved in `win_cells` for the highlighter.
- **Draw:** if nobody won and there is no empty box left, `draw = True`.

### Part 4: User input and drawing the X / O

- **`user_click()`:**
  1. Gets the mouse position with `pg.mouse.get_pos()`, as in the guide.
  2. Turns `(x, y)` into `(row, col)` using `get_cell()`: `col = (x - BOARD_X) // cell`, `row = (y - BOARD_Y) // cell`.
  3. If the box is empty, it puts the current mark in `board[row][col]`, plays the click sound, calls `check_win()`, and passes the turn to `next_player()`.
  4. If the box is taken, it plays the error sound and does nothing else.
- **`drawXO(row, col, mark)`:** blits the mark's picture centred in its box. With `see_through=True`, the same function draws the faint preview.

### Part 5: Reset and the infinite loop

- **`reset_game()`:** waits 2 seconds with `time.sleep(2)` so everyone sees the result. Then it empties the board, picks the next starting player, clears `winner` / `draw`, and adds 1 to the round number. The scores stay. `pg.event.clear()` throws away any clicks made during the pause.
- **The main loop** (at the bottom of the file):
  ```
  while True:
      for event in pg.event.get():
          QUIT              -> close the game (sys.exit)
          MOUSEBUTTONDOWN   -> user_click()
          KEYDOWN           -> R / M / Esc
      draw_board()
      draw_status()
      pg.display.update()
      if the round is over: reset_game()
      CLOCK.tick(fps)
  ```
  `CLOCK.tick(30)` keeps the game at 30 frames a second, so it doesn't use 100% of the CPU.

---

## What we changed from the guide, and why

| Guide | This project | Why |
|---|---|---|
| Draws a mark once when you click | Redraws the whole screen every frame | Needed for the hover preview that follows the mouse |
| `drawXO()` stores the mark *and* draws it | `user_click()` stores it, `drawXO()` only draws | Because everything is redrawn each frame, drawing and storing are kept separate |
| Checks 8 lines written out by hand | `check_win()` builds the lines with loops | Works for 3 × 3, 4 × 4 and 5 × 5 with the same code |
| `pg.transform.scale()` | `pg.transform.smoothscale()` | Same job, smoother result |
| Black status bar, plain text | Brown-paper bar with the current mark and a scoreboard | Design |

## Extras added on top of the guide

1. **2, 3 or 4 players**, with board sizes 3 × 3, 4 × 4 and 5 × 5.
2. **Sound effects:** click, "box taken" error, win, draw, and menu.
3. **Scoreboard** that carries over between rounds, plus a round counter.
4. **Hover preview:** a faint copy of your mark shows in the box under the mouse.
5. **Winning highlighter:** a yellow swipe grows across the winning three.
6. **Fair starts:** a different player starts each round.

## Likely questions from the teacher

- **Why is `board` a list of lists?** Each inner list is one row, so `board[row][col]` is exactly one box. The rows-and-columns layout makes the win checks easy to write.
- **How does the game know which box was clicked?** It subtracts where the grid starts from the mouse position, then divides by the box size using integer division (`//`).
- **Why `time.sleep(2)` in `reset_game()`?** So players can see who won before the board clears. Clicks made during that pause are thrown away with `pg.event.clear()`.
- **What does `blit` do?** It copies one picture onto another: the paper onto the window, then the marks onto the paper.
- **What is `convert_alpha()`?** It prepares a picture with transparent parts (the PNG marks) so pygame can draw it quickly.
- **Why draw the highlighter as a polygon?** A thick diagonal `pg.draw.line()` gets slanted ends. Four corners worked out from the line's direction give a clean, straight-edged swipe.

## Credits

- Sounds: from the earlier turtle Tic-Tac-Toe by NJ Production.
- Fonts: *Caveat Brush* (Pablo Impallari) and *Patrick Hand* (Patrick Wagesreiter), SIL Open Font License.
- Images: drawn for this project in a brush-and-notebook style, based on the X / O pictures in the project guide.
