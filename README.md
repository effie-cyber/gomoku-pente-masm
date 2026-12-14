# Gomoku / Pente Hybrid (x86 MASM)

A console-based 2-player strategy game written in 32-bit x86 Assembly (MASM) using the **Irvine32** library and native **Win32 APIs** (`kernel32.lib`, `user32.lib`, `gdi32.lib`). Developed as a semester project for **CEL-324: Computer Organization and Assembly Language** at Bahria University, Islamabad.

## Features

* **Hybrid Ruleset (Gomoku + Pente):**
  * **Five-in-a-Row Win:** Align 5 or more consecutive stones horizontally, vertically, or diagonally.
  * **Capture Win (Pente Mechanic):** Flank and capture pairs of opponent stones (`X - O - O - X`); reaching 10 captured stones (5 pairs) wins the round immediately.
* **Configurable Match Setup:**
  * **Game Modes:** Human vs. Human or Human vs. Priority-Based AI.
  * **Board Sizes:** Switchable `9x9` or `13x13` grid layouts using flat row-major index arithmetic (`row * boardSize + col`).
  * **Multi-Round Series:** Play multi-round matches with a live series scoreboard tracking round wins and total captures.
* **Priority-Based AI Opponent:** Evaluates board states to prioritize immediate winning moves, block opponent threats, execute stone captures, and favor central board control.
* **x87 FPU Statistics:** Computes floating-point win percentages at the end of a series using hardware x87 FPU instructions (`FILD`, `FDIV`, `FMUL`, `FISTP`).
* **Win32 File I/O Persistence:** Exports series parameters, final win counts, capture totals, and match outcomes to `gomoku_pente_stats.txt` via `CreateFileA` and `WriteFile`.

## Tech Stack & Dependencies

* **Language:** x86 Assembly (MASM / `ml.exe`)
* **IDE & Target:** Microsoft Visual Studio (`Debug` / `Win32` configuration)
* **Libraries:** `Irvine32.lib`, `kernel32.lib`, `user32.lib`, `gdi32.lib`

## Project Structure

* `main.asm` — Complete assembly source code (menu system, board rendering, move validation, win/capture detection, AI decision logic, x87 FPU stats, and Win32 file output)
* `fixed.vcxproj` — Visual Studio MASM project configuration
* `gomoku_pente_stats.txt` — Sample output log generated upon completing a series

## How to Build & Run

1. Open `fixed.vcxproj` in **Visual Studio** on Windows with the **Irvine32** library configured in your include and library directories.
2. Ensure the active solution configuration is set to **Debug** and **Win32** (`x86`).
3. Press **Ctrl + F5** (or click **Local Windows Debugger**) to assemble, link, and run the game.
4. Complete a series to generate `gomoku_pente_stats.txt` in the project's working directory.
