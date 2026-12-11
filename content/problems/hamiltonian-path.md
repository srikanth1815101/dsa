---
title: "Hamiltonian Path"
date: 2026-09-27T20:47:00+05:30
difficulty: "Medium"
topics: ["Graph", "Backtracking", "DFS"]
companies: ["Amazon", "Google", "Microsoft"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/HamiltonianPath/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/HamiltonianPath/engineering"

hints:
  - "Use backtracking with a visited set or boolean array, tracking the number of vertices visited along the path."
  - "When the path contains all vtces vertices, check if the last vertex shares an edge with the starting vertex: append '*' if a closing edge exists (Hamiltonian Cycle), otherwise append '.' (Hamiltonian Path)."

youtubeId: ""

solutionUrl: "/solutions/hamiltonian-path-solution/"

timeComplexity: "O(V!)"
spaceComplexity: "O(V)"

examples:
  - input: "vtces = 4, edges = [[0, 1, 1], [1, 2, 1], [2, 3, 1], [3, 0, 1]], src = 0"
    output: "[\"0123*\", \"0321*\"]"
    explanation: "Both paths visit all 4 vertices and have an edge from the end back to the start, forming Hamiltonian cycles."
  - input: "vtces = 4, edges = [[0, 1, 1], [1, 2, 1], [2, 3, 1]], src = 0"
    output: "[\"0123.\"]"
    explanation: "The path visits all 4 vertices but vertex 3 does not connect back to 0, forming a Hamiltonian path."

constraints:
  - "1 <= vtces <= 10"
  - "0 <= edges.length <= 45"
  - "edges[i].length == 3 where edges[i] = [u, v, wt]"
  - "0 <= src < vtces"

realWorld:
  - title: "Travelling Salesperson Tour Construction"
    description: "Determining closed delivery rounds that visit every customer city exactly once before returning to the distribution hub."
  - title: "DNA Fragment Assembly (Eulerian vs Hamiltonian)"
    description: "Reconstructing full genome nucleotide sequences by ordering overlapping read fragments."
  - title: "Circuit Board Drilling Path Optimization"
    description: "Minimizing drill head movement time by finding a single contiguous path visiting every hole position."
---
<!-- All rights reserved to CSRGO DSA -->

An undirected graph has `vtces` vertices labelled `0` to `vtces - 1`, with its edges listed in the 2D array `edges` as `[u, v, wt]`.

Starting at vertex `src`, find every **Hamiltonian Path** and **Hamiltonian Cycle**:

- A **Hamiltonian Path** visits each vertex exactly once. Write it as its vertices followed by `.` (for example, `0123.`).
- A **Hamiltonian Cycle** is a Hamiltonian Path whose final vertex also has an edge back to `src`. Write it with `*` at the end instead (for example, `0123*`).

Return all of them sorted in ascending lexicographical order.
