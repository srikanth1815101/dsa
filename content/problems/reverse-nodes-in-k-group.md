---
title: "Reverse Nodes in K Group"
date: 2026-09-27T10:42:00+05:30
difficulty: "Hard"
topics: ["Linked List", "Recursion"]
companies: ["Amazon", "Microsoft", "Google"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/ReverseNodesInKGroup/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/ReverseNodesInKGroup/engineering"

hints:
  - "Before reversing any segment, verify that at least k nodes are present ahead; if not, keep the remaining nodes unchanged."
  - "Reverse the segment of k nodes and recursively link the tail of the current reversed group to the result of reversing the rest of the list."

youtubeId: ""

solutionUrl: "/solutions/reverse-nodes-in-k-group-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "arr = [1, 2, 3, 4, 5], k = 2"
    output: "[2, 1, 4, 3, 5]"
    explanation: "Nodes are reversed in groups of 2. The remaining single node 5 stays unchanged."
  - input: "arr = [1, 2, 3, 4, 5], k = 3"
    output: "[3, 2, 1, 4, 5]"
    explanation: "The first 3 nodes [1, 2, 3] are reversed to [3, 2, 1]. The remaining 2 nodes stay as [4, 5]."

constraints:
  - "1 <= k <= arr.length <= 5000"
  - "0 <= arr[i] <= 1000"
  - "You may not alter values within nodes; only node connections may be changed."

realWorld:
  - title: "DMA Burst Transaction Ordering"
    description: "Reordering chunks of DMA memory transmission descriptors into reverse chronological order for hardware bus bursts."
  - title: "Cryptographic Feistel Block Reversals"
    description: "Inverting round keys and sub-block linked chains in symmetric block ciphers."
  - title: "Audio Frame Buffer Windowing"
    description: "Inverting granular window samples in chunks of size k for backward audio convolution effects."
---
<!-- All rights reserved to CSRGO DSA -->

A linked list is given as the array `arr`. Split it into consecutive groups of `k` nodes and reverse the order of nodes within each full group, then return the result as an array.

`k` is positive and no larger than the list's length. If the final group has fewer than `k` nodes, leave it as it is.

Move the nodes themselves rather than swapping their values, and try to use only $O(1)$ extra memory.
