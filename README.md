<div align="center">

# 🧩 Python Sudoku Solver

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg?style=for-the-badge&logo=python)](https://www.python.org/)
[![Beginner Friendly](https://img.shields.io/badge/Beginner-Friendly-brightgreen.svg?style=for-the-badge)](https://github.com/yourusername/sudoku-solver)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

*A clean, highly readable, and beginner-friendly Sudoku solver using the classic Backtracking algorithm.*

---

**[ 📸 Insert a GIF or Screenshot of your terminal output here ]**

</div>

## 📖 About The Project

This project is designed to be the perfect introduction to algorithmic problem-solving in Python. While many Sudoku solvers rely on advanced heuristics (like AC-3 or MRV) which can be intimidating for non-coders, this project utilizes a straightforward **"Guess and Check" (Backtracking)** method. 

The code is heavily simplified, variables are named in plain English, and it runs with zero external dependencies.

### ✨ Key Features
* **Zero Dependencies:** Written purely in standard Python. No `pip install` required.
* **Highly Readable:** Stripped of complex jargon to make the logic accessible to beginners.
* **Batch Processing:** Automatically reads and solves multiple text-based Sudoku boards in a single run.
* **Scalable Difficulty:** Proven to solve Easy, Medium, Hard, and Very Hard puzzles.

---

## 🧠 How It Works (The Algorithm)

The solver uses a **Recursive Backtracking Algorithm**. Here is how it "thinks":

1. **🔍 Scan:** Look for the first empty cell (represented by a `0`).
2. **🤔 Guess:** Try placing a number from `1` to `9` in that cell.
3. **✅ Validate:** Check if that number breaks any Sudoku rules (is it already in the same row, column, or 3x3 box?).
4. **➡️ Advance:** If it fits, lock it in for now and move to the next empty cell.
5. **🔙 Backtrack:** If we reach a cell where *no* number from 1-9 works, we hit a dead end. The algorithm backs up to the previous cell, resets it, and tries the next possible number.

---

## 📂 File Structure

```text
📦 sudoku-solver
 ┣ 📜 solver.py       # The main execution script and algorithm
 ┣ 📜 EASY.txt        # Sample board: Easy difficulty
 ┣ 📜 MEDIUM.txt      # Sample board: Medium difficulty
 ┣ 📜 HARD.txt        # Sample board: Hard difficulty
 ┗ 📜 HARD2.txt       # Sample board: Very Hard difficulty
🚀 Getting Started
Prerequisites
You only need Python 3.x installed on your machine.

Installation & Usage
Clone the repository (or download the ZIP file):

Bash
git clone [https://github.com/yourusername/sudoku-solver.git](https://github.com/yourusername/sudoku-solver.git)
cd sudoku-solver
Run the script:

Bash
python solver.py
View the output:
The terminal will print out the original filename and the fully solved 9x9 grid beneath it.

📝 Input File Format
To test your own Sudoku puzzles, create a .txt file using the following rules:

The board must be exactly 9 lines long.

Each line must contain exactly 9 digits.

Use 1-9 for the given puzzle clues.

Use 0 for empty/blank spaces.

Do not use spaces between the numbers.

Plaintext
004030050
609400000
005100489
000060930
300807002
026040000
453009600
000004705
090050200
🤝 Contributing
Contributions, issues, and feature requests are welcome! If you want to add more test boards or optimize the visual output of the board in the terminal, feel free to fork this repository and submit a Pull Request.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

📜 License
Distributed under the MIT License. See LICENSE for more information.
