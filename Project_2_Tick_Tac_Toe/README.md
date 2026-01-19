# Tic-Tac-Toe AI 🎮

An unbeatable Tic-Tac-Toe game powered by the Minimax algorithm. Play against an AI that calculates the optimal move for every game state.

## Features

- **Minimax Algorithm**: AI uses game theory to make perfect decisions
- **Unbeatable AI**: The AI will never lose - at best, you can achieve a draw
- **Interactive Gameplay**: Play directly in the terminal/notebook
- **Visual Board**: Clean ASCII representation of the game board

## How It Works

The AI uses the **Minimax algorithm** to:
1. Simulate all possible future game states
2. Evaluate each state from both perspectives
3. Choose moves that maximize its chances of winning
4. Minimize the player's chances of winning

### Board Layout

```
| 0 | 1 | 2 |
| 3 | 4 | 5 |
| 6 | 7 | 8 |
```

## Usage

1. Open `Tic_Tac_Toe_AI.ipynb` in Jupyter Notebook or Google Colab
2. Run all cells
3. Enter a number (0-8) to place your mark (X)
4. Watch the AI respond with its optimal move (O)
5. Try to beat the AI (spoiler: you can't!)

## Requirements

- Python 3.x
- No external libraries required (uses built-in `math` module)

## Example Gameplay

```
Welcome to Tic-Tac-Toe AI (Minimax)!
|   |   |   |
|   |   |   |
|   |   |   |
Enter move (0-8): 4

AI is thinking...
| O |   |   |
|   | X |   |
|   |   |   |
```

## Project Structure

```
Project_2_Tick_Tac_Toe/
└── Tic_Tac_Toe_AI.ipynb
```

## Algorithm Details

- **Time Complexity**: O(9!) in worst case
- **Space Complexity**: O(9) for the board state
- **Guaranteed Outcome**: Win or Draw for the AI
