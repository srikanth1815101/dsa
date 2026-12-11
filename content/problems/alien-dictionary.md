---
title: "Alien Dictionary"
date: 2026-09-27T20:57:00+05:30
draft: false
difficulty: "Hard"
companies: ["Amazon", "Microsoft", "Google"]
topics: ["Graph", "Topological Sort", "Strings"]
learningPath: "Advanced"
starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/AlienDictionary/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/AlienDictionary/engineering"
hints:
  - "Extract character precedence relationships by comparing each pair of consecutive words at their first differing character."
  - "Be cautious of invalid prefix conditions: if word A is longer than word B but starts with word B, no valid order can exist."
  - "Model the precedence rules as a directed graph where edges represent 'comes before'. Perform topological sort using Kahn's algorithm or DFS."
  - "If the graph contains a cycle or the topological sort cannot include all unique characters, return empty string."
youtubeId: ""
solutionUrl: "/solutions/alien-dictionary-solution/"
timeComplexity: "O(C)"
spaceComplexity: "O(1) or O(U + min(U^2, N))"
examples:
  - input: |
      words = ["wrt", "wrf", "er", "ett", "rftt"]
    output: |
      "wertf"
    explanation: "By comparing adjacent words: 'wrt' and 'wrf' gives 't' -> 'f'; 'wrf' and 'er' gives 'w' -> 'e'; 'er' and 'ett' gives 'r' -> 't'; 'ett' and 'rftt' gives 'e' -> 'r'. A valid topological order is 'wertf'."
  - input: |
      words = ["z", "x"]
    output: |
      "zx"
    explanation: "From 'z' and 'x', 'z' comes before 'x'."

constraints:
  - "1 <= words.length <= 100"
  - "1 <= words[i].length <= 100"
  - "words[i] consists of only lowercase English letters."
realWorld:
  - title: "Ancient Script Collation Order Deduction"
    description: "Linguistics analysis engines infer the alphabetical sort order of extinct or encrypted historical writing systems."
  - title: "User Preference Ranking Order Synthesis"
    description: "Recommendation systems construct global item priority rankings from pairwise user comparison sequences."
  - title: "Custom Database Character Set Collation"
    description: "Database engines determine byte comparison orders for custom localization and language sorting collations."
---
<!-- All rights reserved to CSRGO DSA -->

An alien civilisation writes with the letters of the English alphabet, but ranks those letters in an order you do not know.

You are handed `words`, a list taken from their dictionary that is claimed to be **sorted lexicographically** according to their alphabet. Work out the alphabet order from it:
- Return a string containing every distinct letter that appears, arranged according to the alien order.
- When more than one order is consistent with the list, return the lexicographically smallest one.
- When no order can be consistent, for example because the constraints form a cycle or a longer word appears before its own prefix, return `""`.
