---
title: "Copy List with Random Pointer"
date: 2026-09-27T10:41:00+05:30
difficulty: "Medium"
topics: ["Linked List", "Hashing"]
companies: ["Amazon", "Microsoft", "Adobe"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/CopyListWithRandomPointer/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/CopyListWithRandomPointer/engineering"

hints:
  - "Create a deep copy of each node and interleave it directly next to its original node in the list."
  - "Assign random pointers for cloned nodes using original.random.next, then decouple the cloned list from the original list."

youtubeId: ""

solutionUrl: "/solutions/copy-list-with-random-pointer-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "arr = [[7, -1], [13, 0], [11, 4], [10, 2], [1, 0]]"
    output: "[[7, -1], [13, 0], [11, 4], [10, 2], [1, 0]]"
    explanation: "Each node's value and random index are cloned into an independent deep copy."
  - input: "arr = [[1, 1], [2, 1]]"
    output: "[[1, 1], [2, 1]]"
    explanation: "Node 0 points to node 1 as random, and node 1 points to itself as random."

constraints:
  - "0 <= arr.length <= 1000"
  - "-10^4 <= Node.val <= 10^4"
  - "Node.random is -1 or points to a valid 0-indexed node in the list."

realWorld:
  - title: "Object Graph Serialization & Cloning"
    description: "Deep copying cyclic object graphs in memory with cross-referencing arbitrary object pointers."
  - title: "Virtual Machine State Checkpointing"
    description: "Snapshotting complex heap pointer topologies without breaking interdependent cross-references."
  - title: "DOM Tree Duplication"
    description: "Cloning web browser DOM fragments containing arbitrary event target listeners and cross-element references."
---
<!-- All rights reserved to CSRGO DSA -->

Each node of a linked list of length `n` has the usual `next` pointer plus a `random` pointer, which may refer to any node of the list or be `null`.

Build a deep copy of this list: exactly `n` new nodes with the same values, whose `next` and `random` pointers reproduce the original structure while pointing only at the new nodes, never at nodes of the original list.

The list is given as the array `arr` of pairs `[val, randomIndex]`, where `randomIndex` is the 0-based position of the node that `random` refers to, or `-1` for `null`. Return the copy in the same 2D array of pairs `[val, randomIndex]`.
