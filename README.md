# Micro-project — Traffic Light Simulation

A small C++ graphics program that simulates a traffic light cycle:
**STOP** (red) → **READY** (yellow) → **GO** (green).

## Files

| File | Description |
| --- | --- |
| `traffic light.cpp` | The complete program — intro screen and the traffic light sequence |

## How it works

1. Shows an intro screen ("TRAFFIC LIGHT SIMULATION" / "PRESS ANY KEY TO START").
2. Draws the traffic light housing and lights up **red** with **STOP** for about 2 seconds.
3. Switches to **yellow** with **READY** for about 2 seconds.
4. Switches to **green** with **GO** (and a "Brrrmmm"), then waits for a key press to exit.

## Requirements

This is a legacy Turbo C++ program, not a modern C++ program. It requires:

- Turbo C++ (e.g. Turbo C++ 3.0, often run under DOSBox)
- The Borland Graphics Interface (BGI) headers/libraries it includes:
  `graphics.h`, `conio.h`, `iostream.h`, `stdlib.h`
- The BGI driver path hardcoded in the code: `C:\TC\BGI`

Because of those dependencies, it will not compile as-is with a modern
compiler such as g++ on Windows/Linux/macOS without the BGI library.

## Running

1. Open `traffic light.cpp` in Turbo C++.
2. Compile and run (F9 to compile, Ctrl+F9 to run in the Turbo C++ IDE).
3. Press any key at the intro screen to start the simulation.

## Notes

- The graphics mode is initialised with `initgraph(..., "C:\\TC\\BGI")` —
  update that path if your Turbo C++ installation is different.
- Each light is shown for ~2 seconds using `delay(2000)`.
