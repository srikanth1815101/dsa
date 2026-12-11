---
title: "Evaluate Division"
date: 2026-10-01T01:44:00+05:30
difficulty: "Medium"
topics: ["Graph", "BFS", "DFS"]
companies: ["Amazon", "Google", "Facebook"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/EvaluateDivision/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/EvaluateDivision/engineering"

hints:
  - "Model the equations as a directed weighted graph where an edge from A to B has weight v, and edge from B to A has weight 1/v."
  - "For each query, use DFS or BFS to search for a path from dividend to divisor, multiplying edge weights along the traversal."

youtubeId: ""

solutionUrl: "/solutions/evaluate-division-solution/"

timeComplexity: "O(Q * (V + E))"
spaceComplexity: "O(V + E)"

examples:
  - input: "equations = [[\"a\", \"b\"], [\"b\", \"c\"]] values = [2.0, 3.0] queries = [[\"a\", \"c\"], [\"b\", \"a\"], [\"a\", \"e\"], [\"a\", \"a\"], [\"x\", \"x\"]]"
    output: "[6.00000, 0.50000, -1.00000, 1.00000, -1.00000]"
    explanation: "Given: a / b = 2.0, b / c = 3.0 queries are: a / c = ?, b / a = ?, a / e = ?, a / a = ?, x / x = ? return: [6.0, 0.5, -1.0, 1.0, -1.0]"
  - input: "equations = [[\"a\", \"b\"], [\"b\", \"c\"], [\"bc\", \"cd\"]] values = [1.5, 2.5, 5.0] queries = [[\"a\", \"c\"], [\"c\", \"b\"], [\"bc\", \"cd\"], [\"cd\", \"bc\"]]"
    output: "[3.75000, 0.40000, 5.00000, 0.20000]"
    explanation: "Result is [3.75000, 0.40000, 5.00000, 0.20000]."

constraints:
  - "1 <= equations.length <= 20"
  - "equations[i].length == 2"
  - "1 <= Ai.length, Bi.length <= 5"
  - "values.length == equations.length"

realWorld:
  - title: "Multi-Currency Forex Conversion Engine"
    description: "Evaluating cross-currency exchange rates across illiquid foreign exchange pairs via intermediate currencies."
  - title: "Scientific Unit Conversion Parser"
    description: "Resolving compound dimensional engineering unit equivalencies across distributed sensor frameworks."
  - title: "Cryptocurrency Arbitrage Path Evaluation"
    description: "Tracing token pair swap liquidity ratios across automated market maker decentralized exchanges."
weight: 45
---
<!-- All rights reserved to CSRGO DSA -->

Each `equations[i] = [Ai, Bi]` comes with a real number `values[i]`, telling you that `Ai / Bi = values[i]`. Every `Ai` and `Bi` is a string naming a single variable.

Each query `queries[j] = [Cj, Dj]` asks for the value of `Cj / Dj`.

Return the array `ans` of answers, one per query. Use `-1.0` when an answer cannot be derived from the equations, including when a queried variable never appears in them.

Note: the input is always consistent, and no query requires dividing by zero.
