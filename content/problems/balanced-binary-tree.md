---
title: "Balanced Binary Tree"
date: 2026-09-27T11:04:00+05:30
difficulty: "Easy"
topics: ["Binary Tree", "DFS", "Recursion"]
companies: ["Amazon", "Microsoft", "Google"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/BalancedBinaryTree/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/BalancedBinaryTree/engineering"

hints:
  - "A binary tree is height-balanced if for every node, the heights of its left and right subtrees differ by at most 1."
  - "Use a bottom-up post-order DFS where a subtree returns -1 immediately if it is unbalanced, avoiding redundant top-down re-computations."

youtubeId: ""

solutionUrl: "/solutions/balanced-binary-tree-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(h)"

examples:
  - input: "arr = [3, 9, -1, -1, 20, 15, -1, -1, 7, -1, -1]"
    output: "true"
    explanation: "At every node, the depth difference between left and right subtrees is at most 1, so the tree is height-balanced."
  - input: "arr = [1, 2, 3, 4, -1, -1, 4, -1, -1, 3, -1, -1, 2, -1, -1]"
    output: "false"
    explanation: "The left subtree has height 3 while the right subtree has height 1; the difference 3 - 1 = 2 > 1 violates balance."

constraints:
  - "0 <= arr.length <= 10^5"
  - "-1 denotes a null binary tree reference."
  - "-10^4 <= node.val <= 10^4"

realWorld:
  - title: "Database B-Tree Index Rebalancing"
    description: "Verifying whether an in-memory index partition meets AVL height-invariance invariants before triggering node rotations."
  - title: "Distributed Partition Topology Verification"
    description: "Ensuring worker hierarchy replication trees do not develop lopsided routing chains causing hot spots."
  - title: "Audio Synthesis Signal Graph Verification"
    description: "Validating that audio mixing routing graphs maintain balanced pipeline latencies across symmetric channels."
---
<!-- All rights reserved to CSRGO DSA -->

A binary tree is supplied as its pre-order serialization `arr`, with `-1` standing for `null`.

Call the tree height-balanced when, at every node, the heights of its left and right subtrees differ by at most one. An empty tree counts as balanced. Return `true` if the tree is height-balanced and `false` if it is not.
