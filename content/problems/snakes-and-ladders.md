---
title: "Snakes and Ladders"
date: 2026-10-01T01:43:00+05:30
difficulty: "Medium"
topics: ["Graph", "BFS", "Matrix"]
companies: ["Amazon", "Google", "Microsoft"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/SnakesAndLadders/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/SnakesAndLadders/engineering"

hints:
  - "Flatten the Boustrophedon 2D board into a 1D array indexed from 1 to N^2."
  - "Use BFS to find the shortest path from square 1 to N^2, where each step tests dice rolls from 1 to 6 and follows ladders or snakes."

youtubeId: ""

solutionUrl: "/solutions/snakes-and-ladders-solution/"

timeComplexity: "O(N^2)"
spaceComplexity: "O(N^2)"

examples:
  - input: "board = [[-1, -1, -1, -1, -1, -1], [-1, -1, -1, -1, -1, -1], [-1, -1, -1, -1, -1, -1], [-1, 35, -1, -1, 13, -1], [-1, -1, -1, -1, -1, -1], [-1, 15, -1, -1, -1, -1]]"
    output: "** `4` **"
    explanation: "** - Start at square 1. - Roll dice to reach square 2, which has a ladder to square 15. - Roll dice to reach square 17, which has a snake to square 13. - Roll dice to reach square 19, ladder to 35. - Roll dice to reach square 36. Total moves = 4."
  - input: "board = [[-1, -1], [-1, 3]]"
    output: "** `1` **"
    explanation: "** From square 1, you can roll a 1 to land on square 2, taking the ladder straight to square 3, or roll directly to square 4 if available. Minimum moves = 1."

constraints:
  - "n == board.length == board[i].length"
  - "2 <= n <= 20"
  - "board[i][j]` is either `-1` or in the range `[1, n^2]`."
  - "The squares labeled `1` and `n^2` do not have any ladders or snakes."

realWorld:
  - title: "Game Engine Turn Simulation"
    description: "Computing optimal player moves and guaranteed win paths in probabilistic board games."
  - title: "Workflow Stage Shortcut Analysis"
    description: "Finding the minimum approvals needed in business process pipelines containing fast-track escalations and setbacks."
  - title: "Telecommunication Packet Hopping with Wormholes"
    description: "Optimizing packet routes across satellite networks featuring point-to-point laser links and atmospheric disruptions."
weight: 44
---
<!-- All rights reserved to CSRGO DSA -->

The `n x n` board `board` has its squares numbered `1` to `n^2` in a snaking (boustrophedon) order, starting at the bottom-left cell `board[n - 1][0]`:
- The bottom row is numbered left to right.
- The row above it is numbered right to left.
- The direction keeps alternating up to the top row.

You start on square `1`. Each turn, from square `curr`:
- Pick a target square `next` numbered between `curr + 1` and `min(curr + 6, n^2)`, as if rolling a die.
- If `next` holds a snake or ladder, you must move to where it leads; otherwise you stay on `next`.
- The game ends when you reach square `n^2`.

A square holds a snake or ladder when `board[r][c] != -1`, and `board[r][c]` is where it leads. You follow at most one snake or ladder per roll, even if you land on another.

Return the fewest rolls needed to reach square `n^2`, or `-1` if it cannot be reached.
