---
title: "Integer to Roman"
date: 2026-09-26T20:36:00+05:30
difficulty: "Medium"
topics: ["Strings", "Mathematics", "Greedy"]
companies: ["Amazon", "Microsoft", "Meta"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/IntegerToRoman/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/IntegerToRoman/engineering"

hints:
  - "Use a greedy approach: always subtract the largest possible Roman numeral value from the number."
  - "Include the subtractive forms (900: CM, 400: CD, 90: XC, 40: XL, 9: IX, 4: IV) alongside the primary symbols in decreasing order."

youtubeId: ""

solutionUrl: "/solutions/integer-to-roman-solution/"

timeComplexity: "O(1)"
spaceComplexity: "O(1)"

examples:
  - input: "num = 3"
    output: "\"III\""
    explanation: "3 is represented as 3 ones: III."
  - input: "num = 58"
    output: "\"LVIII\""
    explanation: "L = 50, V = 5, III = 3."

constraints:
  - "1 <= num <= 3999"

realWorld:
  - title: "Formal Event / Super Bowl Year Numbering"
    description: "Automated labeling of ceremonial, sporting, or academic edition milestones in Roman numeral format."
  - title: "Architectural Cornerstone Inscription Engines"
    description: "Translating contemporary calendar build dates into monumental Roman masonry inscriptions."
  - title: "Film and Copyright Registry Metadata"
    description: "Formatting movie release years according to legacy international copyright standards."
---
<!-- All rights reserved to CSRGO DSA -->

Roman numerals use seven symbols:

| Symbol | Value |
|---|---|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

A number is written by converting each decimal place separately, from the largest place to the smallest, and joining the pieces. Places that would need four of the same symbol use the subtractive forms instead (`IV` = 4, `IX` = 9, `XL` = 40, `XC` = 90, `CD` = 400, `CM` = 900). For example, 39 is 30 + 9, written `XXX` + `IX` = `XXXIX`, and 246 is 200 + 40 + 6, written `CC` + `XL` + `VI` = `CCXLVI`.

Convert the integer `num` into Roman numerals and return the resulting string.
