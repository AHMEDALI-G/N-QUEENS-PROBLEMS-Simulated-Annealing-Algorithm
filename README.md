# ♕ N-Queens: Human vs Simulated Annealing

An interactive web game for the **8-Queens problem**. You place queens on the board yourself, then race a **Simulated Annealing (SA)** AI that searches for a conflict-free arrangement. The game compares both solutions and declares a winner.

> Analysis of Algorithms (AOA) semester project. 🎥 Demo video: [`media/demo.mp4`](media/demo.mp4)

---

## 🎯 The Problem

Place **8 queens** on an 8×8 chessboard so that no two queens attack each other (no shared row, column or diagonal). The **cost** of a board is the number of attacking queen pairs. A cost of **0** is a valid solution.

## ✨ Features

- 🧑 **Human mode**: click to place queens and see your cost live
- 🤖 **AI mode**: Simulated Annealing solves the board automatically
- 🐢 **Slow-motion run**: watch the algorithm explore the board step by step
- ⚖️ **Compare**: human cost vs AI cost, and a winner is announced
- 🎉 Toast messages and a confetti celebration on success

## 🧠 How Simulated Annealing Works Here

1. Start from a random board (one queen per row) at a high temperature (`T = 500`).
2. Move one queen to create a **neighbouring** board and compute the change in cost `Δ`.
3. Always accept a better board. Accept a worse board with probability `e^(−Δ/T)`, which helps the search escape local minima.
4. **Cool down** the temperature step by step and keep track of the best board found.
5. Stop when the cost reaches 0 or the system has cooled.

## 📁 Project Structure

```
N-QUEENS-PROBLEMS-Simulated-Annealing-Algorithm/
├── index.html     # UI: board, buttons, styling
├── script.js      # game logic + Simulated Annealing
├── docs/
│   ├── N-Queens-Project-Report.pdf
│   └── N-Queens-Presentation.pptx
└── media/
    └── demo.mp4
```

## 🚀 How to Run

There is no installation step. Everything runs in the browser.

**Option 1:** download or clone the repo and double-click `index.html`.

**Option 2 (VS Code):**
1. Clone the repository:
   ```bash
   git clone https://github.com/AHMEDALI-G/N-QUEENS-PROBLEMS-Simulated-Annealing-Algorithm.git
   ```
2. Open the folder in VS Code and install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

## 🛠️ Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 👨‍💻 Author

**Ahmed Ali** · BS Computer Science, Riphah International University
GitHub: [@AHMEDALI-G](https://github.com/AHMEDALI-G)
