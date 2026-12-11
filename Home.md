Welcome to the FPGA_Tetris wiki!
# Tetris on an FPGA (Verilog, DE1-SoC, VGA)

**ECE 287 final project, Miami University** 
**Team:** A.J. Willis and Gavin Jelen-Kelly

> **Demo video:** [Youtube](https://youtu.be/ZOjebzOEg6s?si=UnJIgOY9ppqNFcu6)
>
> **Source code:** [Github](https://github.com/TheCoolestajwillisKnownToMankind/FPGA_Tetris.git)

<img width="1305" height="664" alt="image_2026-12-11_131720707" src="https://github.com/user-attachments/assets/f0695e90-0238-49ef-bd05-4c732ffa9645" />
<img width="1295" height="717" alt="image_2026-12-11_131727861" src="https://github.com/user-attachments/assets/86653f6f-3ac0-4808-84eb-2b0e518b9467" />


## Contents

1. [The problem](#1-the-problem)
2. [Background](#2-background)
3. [How the design works](#3-how-the-design-works)
4. [Building and running it](#4-building-and-running-it)
5. [How we built it (development process)](#5-how-we-built-it-development-process)
6. [Results](#6-results)
7. [What we did not finish](#7-what-we-did-not-finish)
8. [Conclusion](#8-conclusion)
9. [Citations and acknowledgments](#9-citations-and-acknowledgments)

---

## 1. The problem

We wanted to build a playable version of Tetris completely in hardware on a DE1-SoC FPGA board. The game has to:

- keep track of a 10 x 20 board and the pieces already stacked on it
- drop a random piece, and let the player move it left and right and rotate it
- stop the piece at the walls, the floor and other blocks
- lock the piece in place, clear full rows and count them
- end the game when the stack reaches the top
- draw all of it on a VGA monitor

## 2. Background

**Tetris.** Pieces made of four squares (the seven "tetrominoes": I, O, T, S, Z, J, L) fall down a 10 wide board. A row that is completely filled disappears and the rows above it drop down. The game ends when new pieces no longer fit. Modern Tetris deals pieces with a *7-bag*: all seven pieces are dealt once, in random order, before any piece appears again ([Tetris Wiki: Random Generator](https://tetris.wiki/Bag)).

**The board.** The DE1-SoC has a Cyclone V FPGA, four push buttons (`KEY`), ten switches (`SW`), LEDs, seven-segment displays (`HEX`) and a VGA output. Useful documentation: [Terasic's DE1-SoC User Manual](https://manuals.plus/m/49a5d94cd8990bd10b9579b3cb83fdf98fe0056da7ac3f11a3a615e6472d19ae).

**VGA and the frame buffer.** A VGA monitor expects a picture 640 x 480 pixels in size about 60 times a second, with sync pulses between lines and frames. The professor's driver generates those signals. To keep memory small it stores a 160 x 120 picture and shows every stored pixel as a 4 x 4 block. Our logic writes colors into that small picture, and the driver shows it on the screen. The driver has a signal called `frame_done` that is high during the vertical blanking time, when nothing is being shown. That is the safe time to change the picture.

**Finite state machines.** The game is controlled by a finite state machine (FSM): a small circuit that is always in one named state and moves to another state when a condition is true.

**Debouncing.** A mechanical button bounces between pressed and not pressed for a few milliseconds when it is pressed. Without debouncing, one press could look like many presses. (Technically was not necessary due to the buttons already being debounced)

**Spiral development model.** We built the project in repeating loops of plan, build, test and review, adding more each loop. See [section 5](#5-how-we-built-it-development-process).

## 3. How the design works

This section is written so a classmate could pick up the project and extend it.

### 3.1 Overview

```mermaid
flowchart LR
    IN["Buttons and switches"] --> IC["input_cond.v<br/>uses debounce.v"]
    IC -->|"left, right, rotate pulses"| G["tetris_game.v<br/>uses piece_rom.v, cell_blocked.v"]
    IN -->|"start, fast fall, rotate direction"| G
    G <-->|"lock and clear commands / board bits"| BM["board_memory.v"]
    G -->|"falling piece cells"| R["board_renderer.v"]
    BM -->|"220 board bits"| R
    R -->|"pixel address, color, write"| VF["vga_frame_driver.v<br/>uses vga_driver.v, vga_frame.v"]
    VF --> MON["VGA monitor"]
    G -->|"lines cleared"| S7["seg7.v"]
    S7 --> HEX["HEX1 and HEX0"]
```

`vga_driver_to_frame_buf.v` is the top level. It only wires these blocks together. It keeps the same name and port names as our professor's example top level.

### 3.2 Files

| File | What it does | Source |
|---|---|---|
| `vga_driver_to_frame_buf.v` | Top level. Connects buttons, switches, game, memory, renderer, VGA driver, HEX displays and LEDs. | ours (name and ports from our professor's example) |
| `tetris_game.v` | The game state machine: spawning, gravity, moves, rotation, locking, row clearing, scoring, game over, 7-bag. | ours |
| `piece_rom.v` | Lookup table with the four cell offsets of every piece in every rotation (7 pieces x 4 rotations). | ours |
| `cell_blocked.v` | Says whether one cell is a wall, the floor or an already filled cell. | ours |
| `board_memory.v` | 220 bits holding the locked blocks. Checks if a row is full, clears a row, locks a piece, wipes the board. | ours |
| `board_renderer.v` | Draws the board and the falling piece into the frame buffer during vertical blanking. | ours |
| `input_cond.v` | Debounces the buttons and turns each press into a pulse one clock long. | ours |
| `debounce.v` | Debounce state machine for one button. | professor's, with two changes (see [section 9](#9-citations-and-acknowledgments)) |
| `seg7.v` | Turns a digit into the pattern for a seven-segment display. | ours |
| `vga_frame_driver.v` | Stores the picture in memory, double buffers it and drives the VGA pins. | professor's |
| `vga_driver.v` | Generates the VGA sync signals and pixel positions. | professor's |
| `vga_frame.v`, `vga_frame.qip`, `image.mif` | Memory block for one frame, and its start-up picture. | professor's |

### 3.3 Coordinates and the board

The board is 10 columns wide and 22 rows tall. Row 0 is at the top. Rows 0 and 1 are hidden above the screen and are where pieces appear, so rows 2 to 21 (20 rows) are visible.

`board_memory.v` stores one bit per cell, 220 bits in total. Cell (x, y) is bit number `y*10 + x`. A 1 means a locked block, a 0 means empty.

Because a row is 10 bits, two things become simple shifts:

- **Is row r full?** Shift the board right by `r*10` and check that the bottom 10 bits are all 1.
- **Clear row r:** keep the rows below it, and shift the rows above it by 10 bits so they move down one row. The cleared row is overwritten and the top row becomes empty.

```verilog
// board_memory.v
assign check_row_full = (((board >> (check_row * 10)) & 220'h3FF) == 220'h3FF);
...
board <= (board & below_mask) | ((board & above_mask) << 10);
```

### 3.4 Pieces and rotation

Each piece lives in a 4 x 4 box. `piece_rom.v` gives the four (dx, dy) offsets of the piece's cells inside that box, based on the piece type (0 to 6) and rotation (0 to 3). The board position of a cell is the box position plus the offset. Adding 1 to the rotation turns the piece clockwise and subtracting 1 turns it counter-clockwise. The 2-bit rotation number wraps around from 3 to 0 by itself.

### 3.5 Collision detection

Before any move is accepted the game builds a *trial piece*: the same piece after the wanted move (one column left or right, one row down, or one rotation step). Four copies of `cell_blocked.v` check the four trial cells. A cell is blocked if it is left of column 0, right of column 9, below row 21, or on a locked block. If none of the four is blocked, the move is applied. If the move was a step down and it is blocked, the piece locks.

This "try it first, then commit" idea means the real piece should never end up inside a wall or another block.

### 3.6 The game state machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> NEWPIECE: SW0 up (start)
    NEWPIECE --> SPAWNCHK
    SPAWNCHK --> GAMEOVER: new piece overlaps blocks
    SPAWNCHK --> FALL
    FALL --> FALL: move, rotate or gravity step
    FALL --> LOCK: step down is blocked
    LOCK --> GAMEOVER: locked in the hidden rows
    LOCK --> SCAN
    SCAN --> SCAN: check next row, clear full rows
    SCAN --> NEWPIECE: row 2 checked
    GAMEOVER --> IDLE: SW0 down
```

Flipping SW[0] down in any state also sends the game back to IDLE.

| State | What happens |
|---|---|
| IDLE | Title screen. The board is wiped every clock and the score is reset. Waits for SW[0]. |
| NEWPIECE | Picks the next piece from the 7-bag, puts it at the top center, resets the gravity timer. |
| SPAWNCHK | If the new piece already overlaps blocks, the game is over. |
| FALL | Handles left, right, rotate and gravity. Every move goes through the trial piece check. |
| LOCK | Stores the four cells in `board_memory`. If any cell is in the hidden rows, the game is over. |
| SCAN | Checks rows 21 up to 2. A full row is cleared and the same row is checked again, because the rows above just dropped into it. Each cleared row adds 1 to the score. |
| GAMEOVER | Waits for SW[0] to go down. |

### 3.7 Gravity and the frame tick

The game does not need its own timer. `frame_done` goes high once per video frame, about 60 times a second. The game detects the rising edge, and counts frames. Normally the piece steps down every 30 frames, about 2 rows per second. While KEY[0] is held, it steps down every 2 frames.

### 3.8 Drawing the board

`board_renderer.v` waits for the start of vertical blanking, then writes the whole picture in one pass, one pixel per 50 MHz clock:

- Each board cell is 6 x 6 buffer pixels (24 x 24 real pixels). The last row and column of each cell are dark and make the grid lines.
- The board is 60 x 120 buffer pixels and starts at x = 50, which centers it.
- 20 rows x 10 columns x 36 pixels = 7,200 writes. Vertical blanking lasts about 70,000 clocks, so there is plenty of time.
- The frame buffer address is column major: `address = x*120 + y`.
- Colors: grid line dark gray, empty cell gray, locked block blue, falling piece yellow.

The falling piece is drawn from the game's current piece cells. While there is no live piece (title screen, between pieces, while rows are being cleared) the game sends the renderer cells that are off the board, so nothing extra is drawn.

### 3.9 Buttons and switches

`input_cond.v` inverts the active low keys, sends each through a debounce state machine, and then compares the debounced value with last clock's value. The result is a pulse exactly one clock long on each press. The switches are not debounced. They pass through two flip flops in `tetris_game.v` to avoid timing problems with signals that are not tied to the clock.

### 3.10 The 7-bag

A 7-bit register `used` remembers which pieces have already been dealt from the current bag. A counter that runs through 0 to 6 all the time provides the randomness: when a piece is needed, the picker starts at the counter's value and walks up (6 wraps to 0) to the first piece that is not used yet. That piece is marked used. When all seven are used the register clears and a new bag starts. A new game also starts with an empty bag. Because the counter value at the moment of spawning depends on exactly when the player's pieces land, the order is unpredictable in practice.

```verilog
// tetris_game.v (shortened)
if      (used[a0] == 1'b0) pick = a0;
else if (used[a1] == 1'b0) pick = a1;
...
```

### 3.11 Ideas for extending it

- **New speed rules:** the gravity period comes from the `period` block in `tetris_game.v`. Make it depend on the score for levels.
- **Colors:** all colors are in the `color` block in `board_renderer.v`.
- **Hold piece, next piece preview:** both need more drawing code in the renderer and a few extra registers in the game.
- **Wall kicks and T-spins:** try several nearby trial positions when a rotation is blocked, using the same trial piece idea.
- **Board size:** the sizes are written as numbers in several files (10, 22, 220). Changing them means editing `board_memory.v`, `cell_blocked.v`, `board_renderer.v` and `tetris_game.v` together.

## 4. Building and running it

**Quartus Prime Lite**

1. Create a project for the device `5CSEMA5F31C6` (the DE1-SoC chip). Picking a smaller chip fails: the three frame buffers need 288 memory blocks, and the smaller device does not have enough.
2. Add every `.v` file, `vga_frame.qip` and `image.mif` from the repository.
3. Set `vga_driver_to_frame_buf` as the top level entity.
4. Import the DE1-SoC pin assignments from `c5_model_pin_dump.txt`.
5. Compile, then open Tools, Programmer, , then select Start.

**Controls**

| Input | Action |
|---|---|
| SW[1] | Reset (flip up to reset, flip back down) |
| SW[0] | Start (flip up to play, flip down for a new game) |
| KEY[1] | Move left |
| KEY[2] | Move right |
| KEY[3] | Rotate |
| SW[2] | Rotate direction (down = clockwise, up = counter-clockwise) |
| KEY[0] | Fast fall (hold) |
| HEX1, HEX0 | Lines cleared |
| LEDR[0] | On while playing |
| LEDR[9] | On when the game is over |

## 5. How we built it (development process)

We used the spiral model: each loop was plan, build, test and review, and each loop added to a version that already worked.

| Loop | Goal | Result |
|---|---|---|
| 1 | Plan | Proposal, timeline, and decisions about the board size and controls |
| 2 | Draw the board | Renderer and the professor's VGA driver show a test board and a block, checked on the board and monitor |
| 3 | Game rules | State machine with movement, collision, locking and row clearing |
| 4 | Extras | 7-bag, score on the HEX displays, rotating both ways, hiding the old piece while rows clear |
| 5 | Hardware | Compile for the DE1-SoC, fix problems, run the real game |

## 6. Results

**It works on the board.** The game spawns pieces, moves and rotates them with the buttons, locks them, clears rows, shows the score on the HEX displays, ends when the stack fills up and restarts from the title state. (TODO: check each of these on the board and delete anything you have not seen work.)
 
TODO: add 2 or 3 photos or screenshots here (title screen, mid game, a row clear, game over).
 
**Feature videos.** TODO: replace each link with your own. Each clip also sits next to the text that explains it, so a reader can find it either way.
 
| Feature | What to watch for | Video |
|---|---|---|
| Full demo | Title screen, start, moving, rotating, locking, clearing rows | [Watch on YouTube](https://youtu.be/ZOjebzOEg6s?si=UnJIgOY9ppqNFcu6) |
| Four rows at once (a "Tetris") (3:45) | The four full rows disappear together and the score goes up by 4 (our score counts lines, with no bonus for a Tetris) | [Watch](https://youtu.be/ZOjebzOEg6s?si=UnJIgOY9ppqNFcu6) |
| Game over (3:02) | The stack reaches the top and the game stops. Flipping SW[0] down and up starts a new game | [Watch](https://youtu.be/ZOjebzOEg6s?si=UnJIgOY9ppqNFcu6) |

**Design size.** 

| Item | Value |
|---|---|
| Logic utilization (ALMs) | 2,041 |
| Registers | 652 |
| Block Memory Bits | 2,359,296 |

**Other numbers**

| Item | Value |
|---|---|
| Board | 10 x 22 cells, 220 bits (20 rows visible) |
| Picture | 160 x 120 buffer pixels, 24 bit color, shown at 640 x 480 |
| Redraw | 7,200 pixel writes per frame, out of about 70,000 clocks available |
| Frame rate | about 60 frames per second |
| Normal drop speed | one row every 30 frames, about 2 rows per second |
| Fast drop | one row every 2 frames while KEY[0] is held |

**Problems we ran into, and how we fixed them**

- **Buttons did not behave.** The professor's debounce module had a state that went to the wrong place and a calming window that was far too short. We fixed both (section 9).
- **Fast fall stuck on.** When we first moved fast fall to a key, the piece always dropped fast until the key was pressed. The keys read 1 when released and 0 when pressed, so the fast signal had to be inverted (`~KEY[0]`).
- **Leftover piece while clearing rows.** The yellow falling piece stayed on screen for a moment while rows were being scanned. We now stop drawing the piece when there is no live piece.

## 7. What we did not finish

Our proposal listed several harder features that we did not build: T-spin detection, wall kicks, a hold piece, speed increasing with the score, and NES-style color changes between levels. The design is built so these can be added without changing the drawing and memory blocks. The ideas are in [section 3.11](#311-ideas-for-extending-it).

## 8. Conclusion

We built a playable Tetris in Verilog on the DE1-SoC, with the game rules, the stacked-block memory, the button handling and the VGA drawing all in hardware. The main design ideas were storing the board as 220 bits so that row checks and clears are simple shifts, trying every move on a trial piece before applying it, using the video frame signal as the game clock, and redrawing the picture during vertical blanking. Building it in loops and testing each loop in simulation let us find most problems at home before the board was involved. A classmate could extend it with levels, a hold piece or wall kicks without changing the drawing or memory blocks.

## 9. Citations and acknowledgments

**Provided by our professor (Dr. Peter Jamieson, ECE 287)**

| Element | Where it is in our project | What we changed |
|---|---|---|
| VGA driver, frame buffer driver, frame memory (`vga_driver.v`, `vga_frame_driver.v`, `vga_frame.v`, `vga_frame.qip`, `image.mif`) | Used as provided | Nothing. [Link to files](https://github.com/TheCoolestajwillisKnownToMankind/FPGA_Tetris.git) |
| Example top level (`vga_driver_to_frame_buf.v`) | Same module name and ports; the contents are ours | Replaced the pixel test with our game |
| Debounce module (`debounce.v`) | Used for all four buttons through `input_cond.v` | Two bug fixes and a longer window, shown below. |

Changes we made to the professor's `debounce.v`:

```diff
- reg [7:0]count;
- parameter CALMING_WINDOW = 8'd100;      // unused, about 2 us at 50 MHz
+ reg [19:0]count;
+ parameter CALMING_WINDOW = 20'd500000;  // 10 ms at 50 MHz

  MAYBE_ZERO:
      if (SW == 1'b0 && count > CALMING_WINDOW)
-         NS = ONE;                       // could never go back to 0
+         NS = ZERO;
```

SW_db is also cleared on reset now.

**Other sources**

- 7-bag piece order: [Tetris Wiki, "Random Generator"](https://tetris.wiki/Bag). We used the idea only. Our implementation uses a used-pieces register, not a shuffled list.
- Tetris rules and piece shapes: standard game rules. The rotation tables in `piece_rom.v` were written by us for a 4 x 4 box.
- DE1-SoC board documentation: [Terasic DE1-SoC User Manual](https://manuals.plus/m/49a5d94cd8990bd10b9579b3cb83fdf98fe0056da7ac3f11a3a615e6472d19ae).

**AI assistance.** We used Claude (Anthropic) for help interpreting our professors' files and writing testbenches to test our Verilog code. All code was run and tested by us, and we can explain every part of it.

**Who did what.** TODO: one or two sentences on each team member's part.
