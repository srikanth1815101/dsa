---
title: "Tower of Hanoi"
date: 2026-09-26T20:44:00+05:30
difficulty: "Medium"
topics: ["Recursion", "Divide and Conquer"]
companies: ["Amazon", "Microsoft", "Adobe"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/TowerOfHanoi/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/TowerOfHanoi/engineering"

hints:
  - "Break into three steps: move top n - 1 disks from source to helper tower."
  - "Move disk n from source to destination tower."
  - "Finally, move the n - 1 disks from helper to destination tower."

youtubeId: ""

solutionUrl: "/solutions/tower-of-hanoi-solution/"

timeComplexity: "O(2^n)"
spaceComplexity: "O(n)"

examples:
  - input: "n = 1, src = 1, dest = 2, helper = 3"
    output: "[\"1[1 -> 2]\"]"
    explanation: "Move disk 1 directly from tower 1 to tower 2."
  - input: "n = 2, src = 1, dest = 2, helper = 3"
    output: "[\"1[1 -> 3]\", \"2[1 -> 2]\", \"1[3 -> 2]\"]"
    explanation: "Move disk 1 to helper tower 3, disk 2 to dest tower 2, then disk 1 to dest tower 2."

constraints:
  - "1 <= n <= 16"
  - "src, dest, helper are distinct positive integers"

realWorld:
  - title: "Disk Backup and Migration Protocols"
    description: "Multi-tiered storage volume migration under strict non-overwrite staging constraints."
  - title: "Robotic Gantry Arm Scheduling"
    description: "Sequencing container stacking moves without violating payload weight ordering constraints."
  - title: "Recursive State Space Exploration"
    description: "Benchmarking minimum state-transition graphs in formal verification and model checking."
---
<!-- All rights reserved to CSRGO DSA -->

The Tower of Hanoi puzzle has three towers and `n` disks of different sizes, all starting stacked on tower `src` with the largest disk at the bottom.

Move the whole stack to tower `dest`, using tower `helper` as spare space, while following these rules:
1. Move only one disk at a time.
2. Each move takes the top disk from one tower and places it on another tower, either on top of its stack or on the empty base.
3. Never place a larger disk on a smaller one.

Write each move as `"<disk>[<src> -> <dest>]"` and return the list of moves in order.
