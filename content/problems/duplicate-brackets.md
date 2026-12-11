---
title: "Duplicate Brackets"
date: 2026-09-27T10:01:00+05:30
difficulty: "Easy"
topics: ["Strings", "Stack"]
companies: ["Oracle", "Amazon", "Adobe"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/DuplicateBrackets/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/DuplicateBrackets/engineering"

hints:
  - "Think about using a stack to process characters sequentially until you reach a closing bracket."
  - "If the element at the top of the stack is immediately an opening bracket when you see a closing bracket, no content was enclosed."

youtubeId: ""

solutionUrl: "/solutions/duplicate-brackets-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(n)"

examples:
  - input: "s = \"((a + b) + (c + d))\""
    output: "false"
    explanation: "Every pair of parentheses encloses meaningful distinct sub-expressions."
  - input: "s = \"(a + b) + ((c + d))\""
    output: "true"
    explanation: "The sub-expression (c + d) is enclosed by redundant extra parentheses."

constraints:
  - "1 <= s.length() <= 10^5"
  - "The string s consists of valid balanced parentheses, lowercase English letters, and operators +, -, *, /."
  - "s contains no whitespace characters or spaces are ignored."

realWorld:
  - title: "Compiler Syntax Tree Optimization"
    description: "Compilers prune redundant nested parentheses in abstract syntax trees to generate cleaner bytecode."
  - title: "Formula Simplification in Spreadsheets"
    description: "Spreadsheet calculation engines detect and strip duplicate parentheses entered by users in mathematical formulas."
  - title: "Query Parsing Engines"
    description: "SQL engines identify redundant boolean grouping clauses to optimize database query execution plans."
---
<!-- All rights reserved to CSRGO DSA -->

The string `s` is a balanced algebraic expression that uses parentheses. Decide whether it contains any duplicate (redundant) brackets.

A bracket pair is duplicate when it wraps something that is already wrapped by another pair, such as `((a+b))`, so removing it would not change what the expression means.

Return `true` if at least one duplicate pair exists and `false` otherwise.
