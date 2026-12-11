---
title: "Climb Stairs with Jumps"
date: 2026-09-27T20:12:00+05:30
difficulty: "Medium"
topics: ["Dynamic Programming", "Recursion", "Greedy"]
companies: ["Amazon", "Google", "Microsoft"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/ClimbStairsWithJumps/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/ClimbStairsWithJumps/engineering"

hints:
  - "Define dp[i] as the total number of distinct paths to reach the top stair n starting from stair i."
  - "From stair i, you can take any step size from 1 up to arr[i]. Sum dp[i + j] for all valid jumps where i + j <= n."

youtubeId: ""

solutionUrl: "/solutions/climb-stairs-with-jumps-solution/"

timeComplexity: "O(n * k)"
spaceComplexity: "O(n)"

examples:
  - input: "arr = [3, 2, 0, 4, 1, 2]"
    output: "6"
    explanation: "Starting from stair 0 with target stair 6, there are 6 distinct valid jump paths leading to stair 6."
  - input: "arr = [2, 3, 0, 1]"
    output: "2"
    explanation: "The two valid paths from stair 0 to stair 4 are (0 -> 1 -> 4) and (0 -> 1 -> 2 -> 4 - blocked by 0 jump at 2, so 0 -> 2 -> dead end, leaving 2 valid sequences: 0->1->4 and 0->1->3->4)."

constraints:
  - "0 <= arr.length <= 10^4"
  - "0 <= arr[i] <= 50"
  - "The total number of paths fits within a 32-bit signed integer"

realWorld:
  - title: "Variable Packet Flight Window Routing"
    description: "Determining distinct transmission hop sequences when router buffer capacities restrict forward frame jump sizes per link."
  - title: "Robot Variable Stride Terrain Traversal"
    description: "Computing navigation paths across non-uniform stepping stones where foot-grip limits determine maximum reach from each rock."
  - title: "Compiler Basic-Block Branch Analysis"
    description: "Analyzing execution flow graphs where conditional jumps allow jumping forward across variable instruction offsets."
---
<!-- All rights reserved to CSRGO DSA -->

There are `n` stairs before the top, and `arr[i]` tells you the longest jump allowed from stair `i`.

You begin on stair `0` and want to land exactly on the top, stair `n`. From stair `i` you may jump any distance `j` with `1 <= j <= arr[i]`, provided `i + j <= n`.

Return how many different jump sequences take you from stair `0` to stair `n`.
