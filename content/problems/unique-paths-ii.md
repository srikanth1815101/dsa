---
title: "Unique Paths II"
date: 2026-10-01T01:51:00+05:30
difficulty: "Medium"
topics: ["Dynamic Programming", "Matrix"]
companies: ["Amazon", "Google", "Facebook"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/UniquePathsII/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/UniquePathsII/engineering"

hints:
  - "If a grid cell contains an obstacle, set its paths to 0 since no path can traverse it."
  - "For all other cells, transition using dp[j] = dp[j] + dp[j-1], taking care of the first row and column initialization."

youtubeId: ""

solutionUrl: "/solutions/unique-paths-ii-solution/"

timeComplexity: "O(m * n)"
spaceComplexity: "O(n)"

examples:
  - input: "obstacleGrid = [[0, 0, 0], [0, 1, 0], [0, 0, 0]]"
    output: "2"
    explanation: "There is one obstacle in the middle of the 3x3 grid above. There are two ways to reach the bottom-right corner: 1. Right -> Right -> Down -> Down 2. Down -> Down -> Right -> Right"
  - input: "obstacleGrid = [[0, 1], [0, 0]]"
    output: "1"
    explanation: "Result is 1."

constraints:
  - "m == obstacleGrid.length"
  - "n == obstacleGrid[i].length"
  - "1 <= m, n <= 100"
  - "obstacleGrid[i][j]` is `0` or `1`."

realWorld:
  - title: "Warehouse Robotics Obstacle Avoidance"
    description: "Finding transit routes for autonomous forklifts around dynamic pallet storage obstructions."
  - title: "PCB Trace Routing with Exclusion Zones"
    description: "Computing allowable copper trace pathways on printed circuit boards avoiding drill holes and heatsinks."
  - title: "Urban Flood Evacuation Route Mapping"
    description: "Determining viable downtown street paths navigating around inundated intersections during storm surges."
weight: 52
---
<!-- All rights reserved to CSRGO DSA -->

A robot starts in the **top-left cell** `grid[0][0]` of the `m x n` grid `obstacleGrid` and wants to reach the **bottom-right cell** `grid[m - 1][n - 1]`. Each move goes either one cell down or one cell right.

Cells marked `1` are blocked and cannot be entered; cells marked `0` are free.

Return how many different routes the robot can take to the bottom-right cell. The answer never exceeds $2 \times 10^9$.
