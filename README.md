# Console Battleship Game (C++)

A classic turn-based Battleship game built in C++ featuring color-coded console graphics, private screen-clearing turns, and robust placement/combat validation.

## 🎮 Features
* **Two-Player Local Play:** Compete head-to-head as Player Blue vs. Player Red.
* **Vibrant Console Colors:** Custom colors for different ships (Carrier, Submarine, etc.), Hits (Red), and Misses (Gray).
* **Smart Validation:** Automatic prevention of overlapping ships, out-of-bounds placements, and double-striking coordinates.
* **Pass-and-Play Design:** Screens are cleared between turns to keep your fleet's positions secret from your opponent.

## 🛠️ System Requirements
This game uses Windows-specific APIs (`<windows.h>` and `<conio.h>`) for console color rendering and keyboard input. It is designed to run natively on **Windows**.

## 🚀 How to Compile & Run
Compile using any standard C++ compiler (such as GCC/g++):
```bash
g++ -o Battleship Battle_Ship_Game.cpp
./Battleship