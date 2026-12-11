---
title: "String to Integer (atoi)"
date: 2026-09-26T20:37:00+05:30
difficulty: "Medium"
topics: ["Strings", "Mathematics"]
companies: ["Amazon", "Microsoft", "Facebook"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/StringToIntegerAtoi/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/StringToIntegerAtoi/engineering"

hints:
  - "Trim leading whitespaces first."
  - "Look for an optional sign character ('+' or '-')."
  - "Parse consecutive digits while watching for 32-bit signed integer overflow; clamp to Integer.MIN_VALUE or Integer.MAX_VALUE when exceeded."

youtubeId: ""

solutionUrl: "/solutions/string-to-integer-atoi-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(1)"

examples:
  - input: "s = \"42\""
    output: "42"
    explanation: "The parsed number is 42."
  - input: "s = \"   -42\""
    output: "-42"
    explanation: "Leading spaces are skipped and negative sign is applied."

constraints:
  - "0 <= s.length() <= 200"
  - "s consists of English letters (lower-case and upper-case), digits (0-9), ' ', '+', '-', and '.'."

realWorld:
  - title: "Compiler and Interpreter Lexers"
    description: "Parsing numeric literals from source code token streams into machine registers."
  - title: "HTTP Query Parameter Parsing"
    description: "Converting URL query parameters (e.g. page numbers or resource IDs) from strings to safe integers."
  - title: "CSV and Flat-File Ingestion Engines"
    description: "Handling messy text fields with arbitrary spacing and signs during database bulk loads."
---
<!-- All rights reserved to CSRGO DSA -->

Write `myAtoi(string s)`, which turns a string into a 32-bit signed integer by following these steps in order:

1. **Whitespace**: skip any leading spaces (`" "`).
2. **Sign**: if the next character is `'-'` or `'+'`, use it as the sign; otherwise the number is positive.
3. **Digits**: read consecutive digits, ignoring leading zeros, until a non-digit or the end of the string. If no digits are read, the result is `0`.
4. **Clamping**: if the value falls outside the 32-bit signed range `[-2^31, 2^31 - 1]`, replace it with the nearest end of that range: anything below `-2^31` becomes `-2^31`, and anything above `2^31 - 1` becomes `2^31 - 1`.

Return the resulting integer.
