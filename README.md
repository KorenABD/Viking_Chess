# Vikings Chess Game

A Java implementation of Hnefatafl (Vikings Chess), a strategic board game from medieval Scandinavia.

## Overview

This is a turn-based strategy game played on an 11x11 board between two players:
- **Defender** (Player 1): Controls the King and 12 pawns
- **Attacker** (Player 2): Controls 24 pawns

## How to Run

1. Make sure you have Java installed on your system`
2. Run the game:
   ```bash
   java Main
   ```

## Game Rules

### Objective
- **Defender wins**: Get the King to any corner of the board (0,0), (0,10), (10,0), or (10,10)
- **Attacker wins**: Capture the King by surrounding it on all sides

### Movement
- All pieces move like a rook in chess (horizontally or vertically, any number of squares)
- Pieces cannot jump over other pieces
- Only the King can occupy corner squares

### Capturing
- Pawns are captured by being surrounded on two opposite sides by enemy pieces
- The King is captured when completely surrounded by attackers
- Captured pieces are removed from the board

## Features

- Graphical user interface
- Move validation
- Game statistics tracking
- Undo functionality
- Win condition detection

## Game Statistics

After each game, the following statistics are displayed:
1. Piece movement paths
2. Kill counts for each pawn
3. Total squares moved by each piece
4. Most visited board positions

## Project Structure

- `Main.java` - Application entry point
- `GameLogic.java` - Core game logic and rules
- `King.java` / `Pawn.java` - Piece implementations
- `ConcretePlayer.java` - Player management
- `Position.java` - Board coordinate system
- Various comparator classes for statistics

---

*Based on the ancient Norse board game Hnefatafl*