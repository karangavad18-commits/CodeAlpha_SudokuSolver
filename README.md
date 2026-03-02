# 🧩 Sudoku Solver in C++

A C++ implementation of a 9x9 Sudoku Solver using the Backtracking algorithm.  
This project demonstrates recursion, constraint checking, and algorithmic problem-solving.

---

## 🚀 Features

- Solves standard 9x9 Sudoku puzzles
- Uses Backtracking algorithm
- Validates row, column, and 3x3 subgrid constraints
- Modular and readable code structure
- Console-based output

---

## 🧠 Algorithm Used

### Backtracking

The solver works by:

1. Finding an empty cell (represented as 0)
2. Trying numbers from 1 to 9
3. Checking if the number is valid:
   - Not already in the row
   - Not already in the column
   - Not already in the 3x3 subgrid
4. Recursively solving the remaining grid
5. If no valid number works → backtrack

---

## ⏱ Time Complexity

Worst case:O(9^(n²))
