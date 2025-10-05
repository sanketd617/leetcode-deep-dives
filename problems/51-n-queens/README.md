## ❓ Problem statement ([LeetCode](https://leetcode.com/problems/n-queens/))
The n-queens puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other.

Given an integer `n`, return all distinct solutions to the n-queens puzzle. You may return the answer in any order.

Each solution contains a distinct board configuration of the n-queens' placement, where 'Q' and '.' both indicate a queen and an empty space, respectively.

## 🤔 Think
What is the minimum and maximum value of `n`?
> 1 <= n <= 9 (From constraints)

## 🧩 Examples
Example 1:

```
Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
Explanation: There exist two distinct solutions to the 4-queens puzzle as shown above
```

Example 2:

```
Input: n = 1
Output: [["Q"]]
```

## 🚀 Deep dive
Let's think about how to solve this problem in real world.

Step 1: Let's start by placing the queen at every cell of the first row. Let's start with the top-left corner.

```
Q...
....
....
....
```

Step 2: Next, we move to the second row. Why skip directly to the second row? That's because we have already placed the queen in the first row, and we know that two queens cannot be placed in the same row.

Step 3: We try placing the queen in each cell in the second row and check whether the chess board remains in valid configuration i.e. none of the placed queens are attacking each other.

Step 4. If placing the queen in a cell leads to an invalid configuration, we remove it (backtrack) and try the next cell in the same row.

```
Q...            Invalid configuration.              Q...            Invalid configuration.              Q...
Q...            remove and try next cell            .Q..            remove and try next cell            ..Q.
....            ------------------------>           ....            ------------------------>           ....
....                                                ....                                                ....
```

Step 5: If we successfully place a queen in any cell in the second row, we move to the third row, for the same reason as before (step 2).

Step 6: If we cannot place a queen in any of the cells in the second row, we move to the previous row, remove the previously placed queen and try placing it in next available cell.

```
Q...            Queen cannot be placed              Q...            Try next the cell.                  Q...
..Q.            in the 3rd row. Backtrack.          ....            ------------------------>           ...Q
....            Remove the last queen.              ....                                                ....
....            ------------------------>           ....                                                ....
```

Step 7: Once we find a chess board configuration that's valid, we record the board configuration as one of the solutions.
```
.Q..
...Q
Q...
..Q.
```

Step 8: Repeat steps 3, 4, 5, 6 and 7 until all the rows have been processed i.e. we have placed a queen in each of the `n` rows.

Now let's implement this solution.

```java
class Solution {

    public List<List<String>> solveNQueens(int n) {
        List<List<String>> answer = new ArrayList<>();

        // 2D boolean array to track the placement of the `n` queens.
        // `board[i][j] = true` means a queen is placed in row `i` and column `j`.
        boolean[][] board = new boolean[n][n];

        solve(answer, board, 0);
        return answer;
    }


    private void solve(List<List<String>> answer, boolean[][] board, int row) {
        if (row == board.length) {
            // All rows have been processed; record the current configuration as a valid solution.
            answer.add(constructAnswer(board));
            return;
        }

        for (int col = 0; col < board.length; col++) {
            if (!isValid(board, row, col)) {
                // Skip this cell if placing a queen here leads to an invalid configuration.
                continue;
            }

            // Place a queen in the current row and column.
            board[row][col] = true;

            // Recurse to the next row.
            solve(answer, board, row + 1);

            // Remove the queen from the current cell.
            board[row][col] = false;
        }
    }

    private boolean isValid(boolean[][] board, int row, int col) {
        // Check if a queen is already present in the same column
        for (int i = 0; i < row; i++) {
            if (board[i][col]) {
                return false;
            }
        }

        // No need to check for the same row since we place only one queen per row.

        // Check if a queen is already present in the top-left diagonal
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j]) {
                return false;
            }
        }

        // Check if a queen is already present in the top-right diagonal
        for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {
            if (board[i][j]) {
                return false;
            }
        }

        return true;
    }

    private List<String> constructAnswer(boolean[][] board) {
        List<String> answer = new ArrayList<>();
        for (boolean[] row : board) {
            StringBuilder answerRowBuilder = new StringBuilder();
            for (boolean cell : row) {
                if (cell) {
                    answerRowBuilder.append("Q");
                } else {
                    answerRowBuilder.append(".");
                }
            }
            answer.add(answerRowBuilder.toString());
        }
        return answer;
    }
}
```

Woah, we did it! Now let's analyze the time and space complexity of this solution.

* **Time complexity:** Since we have `n` choices in the first row, `n - 1` choices in the second row, and so on, the final time complexity becomes `O(n * (n - 1) * (n - 2) * ... * 1)` i.e. **O(n!)**.
* **Space complexity:** The recursion depth can go upto `n` since we are exploring all the rows. Additionally, we are using a `n x n` boolean array to keep track of the queen placements. Hence, **O(n + n<sup>2</sup>)** extra space which simplifies to **O(n<sup>2</sup>)**.
