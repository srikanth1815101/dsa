---
title: "Next Permutation"
date: 2026-10-01T01:07:00+05:30
difficulty: "Medium"
topics: ["Arrays", "Two Pointers", "Greedy"]
companies: ["Adobe", "Amazon", "Google"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/NextPermutation/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/NextPermutation/engineering"

hints:
  - "Find the first index from the right where nums[i] < nums[i + 1], marking where the suffix decreases."
  - "Find the smallest element in the suffix strictly greater than nums[i], swap them, and reverse the remaining suffix."

youtubeId: ""

solutionUrl: "/solutions/next-permutation-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "nums = [1, 2, 3]"
    output: "[1, 3, 2]"
    explanation: "The next lexicographical permutation of [1, 2, 3] is [1, 3, 2]."
  - input: "nums = [3, 2, 1]"
    output: "[1, 2, 3]"
    explanation: "Since [3, 2, 1] is in descending order, no larger permutation exists. It wraps to the lowest possible order [1, 2, 3]."

constraints:
  - "1 <= nums.length <= 100"
  - "0 <= nums[i] <= 100"
  - "The replacement must be in place and use constant extra memory"

realWorld:
  - title: "Combinatorial Query Optimization"
    description: "Iterating through join permutations in query plan engines to benchmark sequence costs incrementally."
  - title: "Cryptographic Key Exhaustion"
    description: "Generating successive lexicographical character candidate permutations during deterministic password verification."
  - title: "Robotics Motion Sequence Planning"
    description: "Evaluating waypoint visit sequences for an automated assembly arm moving through successive pick locations."
weight: 8
---
<!-- All rights reserved to CSRGO DSA -->

A **permutation** of an array is any ordering of its elements. For `[1, 2, 3]` the permutations, listed in dictionary (lexicographical) order, are `[1, 2, 3]`, `[1, 3, 2]`, `[2, 1, 3]`, `[2, 3, 1]`, `[3, 1, 2]` and `[3, 2, 1]`.

The **next permutation** is the one that comes immediately after the current ordering in that list. If the current ordering is already the last one (fully descending), wrap around to the first one, which is the elements in ascending order.

Rearrange the integer array `nums` into its next permutation.
