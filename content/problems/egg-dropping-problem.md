---
title: "Egg Dropping Problem"
date: 2026-09-27T20:40:00+05:30
difficulty: "Hard"
topics: ["Dynamic Programming", "Mathematics", "Binary Search"]
companies: ["Google", "Amazon", "Microsoft"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/EggDroppingProblem/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/EggDroppingProblem/engineering"

hints:
  - "Instead of finding the minimum moves for given floors, invert the problem: what is the maximum number of floors you can check with m moves and k eggs?"
  - "The recurrence is dp[m][k] = dp[m - 1][k - 1] + dp[m - 1][k] + 1. Stop when dp[m][k] >= n."

youtubeId: ""

solutionUrl: "/solutions/egg-dropping-problem-solution/"

timeComplexity: "O(k * log n)"
spaceComplexity: "O(k)"

examples:
  - input: "k = 1, n = 2"
    output: "2"
    explanation: "With 1 egg, we must test each floor sequentially from 1 to 2, requiring 2 drops in the worst case."
  - input: "k = 2, n = 6"
    output: "3"
    explanation: "Drop from floor 3. If it breaks, test floors 1 and 2 with the second egg. If not, drop from floor 5. Worst case moves = 3."

constraints:
  - "1 <= k <= 100"
  - "1 <= n <= 10^4"
  - "An egg that survives a drop can be used again."

realWorld:
  - title: "Hardware Stress Threshold Testing"
    description: "Finding the maximum thermal or voltage load a physical semiconductor component can sustain using limited test chips."
  - title: "Network Rate Limiting Boundary Discovery"
    description: "Probing upstream API throughput capacity without triggering catastrophic circuit breaker trips using exponential inquiry bounds."
  - title: "Aerospace Structural Material Failure Profiling"
    description: "Determining structural rupture tolerances for expensive physical prototype airframe components."
---
<!-- All rights reserved to CSRGO DSA -->

You have `k` identical eggs and access to a building whose floors are numbered `1` to `n`.

Somewhere there is a critical floor `f`, with `0 <= f <= n`: an egg dropped from any floor above `f` breaks, and an egg dropped from floor `f` or lower survives.

A move consists of dropping one unbroken egg from a floor `x` of your choice ($1 \le x \le n$). A broken egg is gone for good; an egg that survives can be dropped again.

Return the **fewest moves** that guarantee you can identify `f`, however the drops turn out.
