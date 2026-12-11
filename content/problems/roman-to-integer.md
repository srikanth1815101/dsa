---
title: "Roman to Integer"
date: 2026-09-26T20:35:00+05:30
difficulty: "Easy"
topics: ["Strings", "Mathematics", "Hashing"]
companies: ["Meta", "Uber", "Amazon"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/RomanToInteger/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/RomanToInteger/engineering"

hints:
  - "Roman numerals are usually written largest to smallest from left to right."
  - "If a smaller numeral appears before a larger numeral (e.g., IV or IX), subtract the smaller value instead of adding it."

youtubeId: ""

solutionUrl: "/solutions/roman-to-integer-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "s = \"III\""
    output: "3"
    explanation: "III = 3."
  - input: "s = \"LVIII\""
    output: "58"
    explanation: "L = 50, V = 5, III = 3."

constraints:
  - "1 <= s.length() <= 15"
  - "s contains only the characters ('I', 'V', 'X', 'L', 'C', 'D', 'M')."
  - "It is guaranteed that s is a valid roman numeral in the range [1, 3999]."

realWorld:
  - title: "Legal Document and Copyright Year Parsing"
    description: "Decoding legacy date stamps and statute indices formatted in Roman numerals."
  - title: "Page Numbering in Formal Publications"
    description: "Standardizing preface and appendix page identifiers into numeric database keys."
  - title: "Clock and Horology Display Systems"
    description: "Converting classic dial face Roman markers into modern digital time representations."
---
<!-- All rights reserved to CSRGO DSA -->

Roman numerals use seven symbols: `I`, `V`, `X`, `L`, `C`, `D` and `M`.

| Symbol | Value |
|---|---|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

Usually the symbols are written from largest to smallest and their values are added: `II` is 2, `XII` is `X + II` = 12, and `XXVII` is `XX + V + II` = 27.

Six special pairs use subtraction instead, where a smaller symbol placed before a larger one is subtracted from it:
- `I` before `V` or `X` gives 4 (`IV`) or 9 (`IX`).
- `X` before `L` or `C` gives 40 (`XL`) or 90 (`XC`).
- `C` before `D` or `M` gives 400 (`CD`) or 900 (`CM`).

Convert the Roman numeral string `s` into an integer and return it.
