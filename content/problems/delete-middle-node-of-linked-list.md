---
title: "Delete Middle Node of Linked List"
date: 2026-10-01T01:21:00+05:30
difficulty: "Medium"
topics: ["Linked List", "Two Pointers"]
companies: ["Amazon", "Microsoft", "Adobe"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/DeleteMiddleNodeOfLinkedList/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/DeleteMiddleNodeOfLinkedList/engineering"

hints:
  - "Use the slow and fast pointer approach where fast advances two steps and slow advances one step."
  - "Keep track of the node preceding the slow pointer to remove the middle node in a single pass."

youtubeId: ""

solutionUrl: "/solutions/delete-middle-node-of-linked-list-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "arr = [1, 3, 4, 7, 1, 2, 6]"
    output: "** `[1, 3, 4, 1, 2, 6]` **"
    explanation: "** `n = 7`. The node at index `⌊7 / 2⌋ = 3` with value `7` is removed."
  - input: "arr = [1, 2, 3, 4]"
    output: "** `[1, 2, 4]` **"
    explanation: "** `n = 4`. The node at index `⌊4 / 2⌋ = 2` with value `3` is removed."

constraints:
  - "1 <= arr.length <= 10^5"
  - "1 <= arr[i] <= 10^5"
  - "If the list contains only 1 node, deleting the middle node results in an empty list."
realWorld:
  - title: "Median Telemetry Buffer Trimming"
    description: "Dropping median sampled values from high-frequency sensor queues to conserve memory."
  - title: "Audio Track Playlist Midpoint Pruning"
    description: "Removing the center transition track in a dual-ended continuous audio DJ queue."
  - title: "Network Packet Buffer Balancing"
    description: "Pruning median packets during buffer saturation to balance end-to-end latency."
weight: 22
---
<!-- All rights reserved to CSRGO DSA -->

Remove the middle node from a linked list and return the head of the shortened list.

For a list of `n` nodes, the middle node is the one at 0-based position `⌊n / 2⌋`, where `⌊x⌋` means rounding `x` down to the nearest integer.

- For `n = 1`, `2`, `3`, `4` and `5`, that position is `0`, `1`, `1`, `2` and `2` respectively.

The list is given as an array of integers from head to tail, and the result should be returned the same way.
