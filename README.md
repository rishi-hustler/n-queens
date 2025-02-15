# N-Queens Problem (Java)

## 📌 Overview

The **N-Queens Problem** is a classic backtracking problem where the goal is to place **N queens** on an **N × N chessboard** such that:

* No two queens share the same row
* No two queens share the same column
* No two queens share the same diagonal

This project provides a **Java implementation using Backtracking** to generate **all possible valid solutions**.

---

## 🚀 Algorithm Used

**Backtracking**

* Place queens row by row
* Check if a queen placement is safe
* If unsafe, backtrack and try another position

This approach efficiently prunes invalid configurations early.

---

## 🧮 Time and Space Complexity

* **Time Complexity:** `O(N!)` (worst case)
* **Space Complexity:** `O(N²)` for the chessboard

---

## 🛠️ Requirements

* Java 8 or later
* Any Java IDE or terminal

---

## 📂 Project Structure

```
NQueens.java
README.md
```

---

## ▶️ How to Run

1. Compile the program:

   ```bash
   javac NQueens.java
   ```
2. Run the program:

   ```bash
   java NQueens
   ```

---

## 🔢 Example (N = 4)

### Output:

```
. Q . .
. . . Q
Q . . .
. . Q .

. . Q .
Q . . .
. . . Q
. Q . .
```

Each board represents one valid solution.

---

## 🧠 Key Concepts

* Backtracking
* Recursion
* Constraint Checking
* Chessboard Diagonals

---

## 🔧 Customization

* Change the value of `N` in `main()` to solve for different board sizes
* Modify the program to:

  * Count total solutions
  * Print solutions in matrix form
  * Store solutions in a list

---

## 📚 References

* Classic Backtracking Problems
* Algorithms textbooks and competitive programming resources

---

## 📝 License

Free to use for learning, assignments, and interviews.


