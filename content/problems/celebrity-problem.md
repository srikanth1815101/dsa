---
title: "Celebrity Problem"
date: 2026-09-27T10:11:00+05:30
difficulty: "Medium"
topics: ["Arrays", "Stack", "Two Pointers"]
companies: ["Amazon", "Microsoft", "Flipkart"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/CelebrityProblem/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/CelebrityProblem/engineering"

hints:
  - "If person A knows person B, person A cannot be the celebrity, but person B might be."
  - "Use a stack or two pointers to eliminate non-celebrities one by one until only a single candidate remains, then verify that candidate."

youtubeId: ""

solutionUrl: "/solutions/celebrity-problem-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "mat = [[0, 1, 0], [0, 0, 0], [0, 1, 0]]"
    output: "1"
    explanation: "Person 1 knows nobody (row 1 is all 0s) and everyone else (0 and 2) knows person 1 (column 1 has 1s)."
  - input: "mat = [[0, 1], [1, 0]]"
    output: "-1"
    explanation: "Both people know each other, so neither satisfies the celebrity definition."

constraints:
  - "1 <= mat.length <= 1000"
  - "mat[i].length == mat.length"
  - "mat[i][j] is either 0 or 1, and mat[i][i] == 0."

realWorld:
  - title: "Social Network Centrality Analysis"
    description: "Graph analytics algorithms locate sink vertices with maximum in-degree and zero out-degree representing viral broadcast authorities."
  - title: "Distributed Consensus Leader Identification"
    description: "Network discovery protocols locate dedicated coordinator nodes that are acknowledged by all peers but initiate no outbound pings."
  - title: "Access Control Token Verification"
    description: "Security permission engines identify universal trusted root certificates that trust no subordinate entities."
---
<!-- All rights reserved to CSRGO DSA -->

At a party, `n` guests are numbered `0` to `n - 1`. A guest is the celebrity when all `n - 1` other guests know them, while they know nobody else.

The `n x n` binary matrix `mat` describes who knows whom: `mat[i][j] == 1` means guest `i` knows guest `j`, and `mat[i][j] == 0` means they do not.

Return the celebrity's number, or `-1` if nobody at the party qualifies.
