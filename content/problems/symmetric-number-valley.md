---
title: "Symmetric Number Valley"
date: 2026-09-24T23:36:00+05:30
difficulty: "Easy"
topics: ["Patterns", "Loops"]
companies: ["TCS", "Wipro", "HCL"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/SymmetricNumberValley/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/SymmetricNumberValley/engineering"

hints:
  - "Each row i (from 1 to n) has an increasing left sequence (1 to i) and a decreasing right sequence."
  - "The valley gap between sequences consists of 2 * (n - i) tabs for rows before the final row, while the final row joins at the center peak n."

youtubeId: ""

solutionUrl: "/solutions/symmetric-number-valley-solution/"

timeComplexity: "O(n^2)"
spaceComplexity: "O(n^2)"

examples:
  - input: "n = 4"
    output: "1\t\t\t\t\t\t1\n1\t2\t\t\t\t2\t1\n1\t2\t3\t\t3\t2\t1\n1\t2\t3\t4\t3\t2\t1\n"
    explanation: "For n = 4, numbers ascend to i and descend from i on the flanks, separated by a narrowing valley of tabs until meeting at apex 4 in the final row."
  - input: "n = 2"
    output: "1\t\t1\n1\t2\t1\n"
    explanation: "For n = 2, row 1 has 1 on both sides separated by 2 tabs, and row 2 meets at center value 2."

constraints:
  - "1 <= n <= 50"
  - "Numbers and empty columns in each row must be separated by tab characters (`\\t`)."
  - "Each row must conclude with a newline character (`\\n`) without trailing tabs."

realWorld:
  - title: "Bilateral Bridge Truss Profiling"
    description: "Modeling symmetric cantilever load distributions and arch truss tension lines across suspension span benchmarks."
  - title: "Radar Reflection Valley Analysis"
    description: "Visualizing radar signal return intensity dips and dual-peak interference boundaries across spatial sweeps."
  - title: "Bilateral Stereo Channel Panning"
    description: "Synthesizing cross-fading channel gain matrices where left and right stereo amplitudes mirror symmetrically toward a central blend."
---
<!-- All rights reserved to CSRGO DSA -->

Print a symmetric "valley" of numbers over `n` rows: two number sequences that start far apart and meet in the middle on the last row.

### Pattern Rules
1. In row `i` (from `1` to `n`), the left half counts up from `1` to `i`, with tabs (`\t`) between the numbers.
2. For rows `i < n`, a gap of `2 * (n - i)` tab characters follows the left half, and then the right half counts down from `i` to `1`, again tab-separated.
3. In the last row (`i = n`), the peak value `n` is printed only once in the middle, followed directly by the numbers from `n - 1` down to `1`, tab-separated.
4. End each row with a newline (`\n`), with no trailing tab.
