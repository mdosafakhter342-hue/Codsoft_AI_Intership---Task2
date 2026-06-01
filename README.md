🎮 Tic-Tac-Toe AI using Minimax Algorithm

A Python-based Tic-Tac-Toe game where a human player competes against an AI opponent. The AI uses the Minimax Algorithm, making it impossible to defeat when played optimally.

Features

Human vs AI gameplay

AI powered by the Minimax Algorithm

Detects wins, losses, and draws

Interactive command-line interface

Input validation for incorrect moves

Unbeatable AI strategy


Requirements

Python 3.x


No external libraries are required.

How to Run

1. Save the code in a file named tic_tac_toe_ai.py.


2. Open a terminal or command prompt.


3. Navigate to the project directory.


4. Run the program:



python tic_tac_toe_ai.py

Game Rules

You play as X

AI plays as O

Enter a position number from 1 to 9 to place your mark.


Board Positions

1 | 2 | 3
---|---|---
 4 | 5 | 6
---|---|---
 7 | 8 | 9

Example Gameplay

Tic-Tac-Toe AI
You = X | AI = O

   |   |
---|---|---
   |   |
---|---|---
   |   |

Enter position (1-9): 5

AI is thinking...

 O |   |
---|---|---
   | X |
---|---|---
   |   |

Project Structure

├── tic_tac_toe_ai.py
└── README.md

Algorithm Used

Minimax Algorithm

The AI uses the Minimax Algorithm to evaluate all possible future game states.

AI (O) tries to maximize the score.

Human (X) tries to minimize the score.

Win for AI = +1

Win for Human = -1

Draw = 0


This ensures the AI always chooses the optimal move.

Functions Overview

print_board()

Displays the current game board.

check_winner(player)

Checks whether the specified player has won.

is_draw()

Determines if the game ends in a draw.

minimax(is_maximizing)

Recursively evaluates all possible moves and returns the best score.

ai_move()

Finds and performs the optimal AI move.

player_move()

Accepts and validates player input.

Learning Concepts

This project demonstrates:

Python Functions

Lists and Loops

Recursion

Game Logic

Artificial Intelligence Basics

Minimax Algorithm

Input Validation


Future Improvements

Add Alpha-Beta Pruning for optimization

Implement GUI using Tkinter or Pygame

Add Difficulty Levels

Multiplayer Mode

Score Tracking System


Author

Developed in Python as an Artificial Intelligence and Game Development project.

writing{variant="document" id="58371"}
# 🎮 Tic-Tac-Toe AI using Minimax Algorithm

A Python-based Tic-Tac-Toe game where a human player competes against an AI opponent. The AI uses the **Minimax Algorithm**, making it impossible to defeat when played optimally.

## Features

- Human vs AI gameplay
- AI powered by the Minimax Algorithm
- Detects wins, losses, and draws
- Interactive command-line interface
- Input validation for incorrect moves
- Unbeatable AI strategy

## Requirements

- Python 3.x

No external libraries are required.

## How to Run

1. Save the code in a file named `tic_tac_toe_ai.py`.
2. Open a terminal or command prompt.
3. Navigate to the project directory.
4. Run the program:

```bash
python tic_tac_toe_ai.py
```

## Game Rules

- You play as **X**
- AI plays as **O**
- Enter a position number from **1 to 9** to place your mark.

### Board Positions

```text
 1 | 2 | 3
---|---|---
 4 | 5 | 6
---|---|---
 7 | 8 | 9
```

## Example Gameplay

```text
Tic-Tac-Toe AI
You = X | AI = O

   |   |
---|---|---
   |   |
---|---|---
   |   |

Enter position (1-9): 5

AI is thinking...

 O |   |
---|---|---
   | X |
---|---|---
   |   |
```

## Project Structure

```text
├── tic_tac_toe_ai.py
└── README.md
```

## Algorithm Used

### Minimax Algorithm

The AI uses the Minimax Algorithm to evaluate all possible future game states.

- AI (O) tries to maximize the score.
- Human (X) tries to minimize the score.
- Win for AI = +1
- Win for Human = -1
- Draw = 0

This ensures the AI always chooses the optimal move.

## Functions Overview

### `print_board()`
Displays the current game board.

### `check_winner(player)`
Checks whether the specified player has won.

### `is_draw()`
Determines if the game ends in a draw.

### `minimax(is_maximizing)`
Recursively evaluates all possible moves and returns the best score.

### `ai_move()`
Finds and performs the optimal AI move.

### `player_move()`
Accepts and validates player input.

## Learning Concepts

This project demonstrates:

- Python Functions
- Lists and Loops
- Recursion
- Game Logic
- Artificial Intelligence Basics
- Minimax Algorithm
- Input Validation

## Future Improvements

- Add Alpha-Beta Pruning for optimization
- Implement GUI using Tkinter or Pygame
- Add Difficulty Levels
- Multiplayer Mode
- Score Tracking System

## Author

Developed in Python as an Artificial Intelligence and Game Development project.Yeh README GitHub project ke liye suitable hai aur AI/Minimax concepts ko bhi explain karta hai.
