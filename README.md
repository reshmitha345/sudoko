# Sudoku Solver (Python)

## Overview
Implemented a Python Sudoku Solver that solves any 9×9 puzzle using the backtracking algorithm. The program ensures numbers follow Sudoku rules for rows, columns, and 3×3 sub-grids. Beginner-friendly, clean, and easy to understand.

## Features
- Solves any valid 9×9 Sudoku puzzle
- Uses backtracking for efficient problem solving
- Checks row, column, and 3×3 box constraints
- Clean and readable Python code

## Technologies
- Python 3
- 2D Lists for grid representation
- Backtracking algorithm

## How It Works
1. Empty cells are marked with `0`
2. Algorithm tries numbers 1–9 in each empty cell
3. Validates against row, column, and sub-grid rules
4. Backtracks if a number placement leads to a dead-end
5. Repeats until the puzzle is solved

