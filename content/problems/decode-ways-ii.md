---
title: "Decode Ways II"
date: 2026-10-01T01:14:00+05:30
difficulty: "Hard"
topics: ["Strings", "Dynamic Programming", "Recursion"]
companies: ["Amazon", "Facebook", "Google"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/DecodeWaysII/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/DecodeWaysII/engineering"

hints:
  - "Handle single-character and two-character decodings separately, paying attention to when '*' appears."
  - "A single '*' can be decoded into 9 possible characters (1-9), while paired with '1', '2', or another '*' it unlocks varying branch counts."

youtubeId: ""

solutionUrl: "/solutions/decode-ways-ii-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "s = \"*\""
    output: "9"
    explanation: "The encoded message can represent any of the encoded messages \"1\", \"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", or \"9\" corresponding to 'A' through 'I'."
  - input: "s = \"1*\""
    output: "18"
    explanation: "The encoded message can represent \"11\" through \"19\" (each decoding as a single letter), or '1' followed by ('1' through '9'), yielding 9 + 9 = 18 ways."

constraints:
  - "1 <= s.length <= 10^5"
  - "s[i] is a digit or '*'."
  - "The answer may be very large, return it modulo 10^9 + 7."

realWorld:
  - title: "Telecom Wildcard Frame Demultiplexing"
    description: "Determining combinatorial decoding pathways for noisy serial protocol packets containing dropped or wildcard nibbles."
  - title: "Cryptographic Ambiguous Sequence Recovery"
    description: "Estimating potential plaintext branch spaces for partially degraded keystreams in cryptanalysis workflows."
  - title: "Compiler Grammatical Parser Recovery"
    description: "Branch prediction across wildcard operator terminals in extensible domain-specific language parsers."
weight: 15
---
<!-- All rights reserved to CSRGO DSA -->

Letters `A-Z` are turned into digits with the mapping:
- `'A' -> "1"`
- `'B' -> "2"`
- ...
- `'Z' -> "26"`

Decoding means splitting the digit string into groups and mapping each group back to a letter, and there can be more than one way to do this. For example, `"11106"` can be read as:
- `"AAJF"` from the split `(1 1 10 6)`
- `"KJF"` from the split `(11 10 6)`

A group such as `"06"` is not allowed, because only `"6"`, without a leading zero, maps to `'F'`.

The message here may also contain `'*'`, a wildcard that can stand for any digit from `'1'` to `'9'` (never `'0'`).

For the string `s` made of digits and `'*'`, return the number of possible decodings modulo `10^9 + 7`.
