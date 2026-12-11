---
title: "Minimum Number of Arrows to Burst Balloons"
date: 2026-10-01T02:47:00+05:30
difficulty: "Medium"
topics: ["Arrays", "Sorting", "Greedy"]
companies: ["Amazon", "Google", "Facebook"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/MinimumNumberOfArrowsToBurstBalloons/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/MinimumNumberOfArrowsToBurstBalloons/engineering"

hints:
  - "Sort the balloon intervals by their end coordinates xend."
  - "Place an arrow at the end coordinate of the first balloon; skip all subsequent balloons that start before or at this arrow position."

youtubeId: ""

solutionUrl: "/solutions/minimum-number-of-arrows-to-burst-balloons-solution/"

timeComplexity: "O(n log n)"
spaceComplexity: "O(1)"

examples:
  - input: "points = [[10,16],[2,8],[1,6],[7,12]]"
    output: "2"
    explanation: "First arrow at x = 6 bursts [2,8] and [1,6]. Second arrow at x = 12 bursts [10,16] and [7,12]."
  - input: "points = [[1,2],[3,4],[5,6],[7,8]]"
    output: "4"
    explanation: "None of the balloon intervals overlap, so 4 separate arrows are required."

constraints:
  - "1 <= points.length <= 10^5"
  - "points[i].length == 2"
  - "-2^31 <= xstart < xend <= 2^31 - 1"

realWorld:
  - title: "Sensor Calibration Trigger Grouping"
    description: "Minimizing hardware sync strobe pulses across overlapping sensor sampling windows."
  - title: "Batch Server Task Scheduling"
    description: "Minimizing batch job worker wakeups that can process overlapping queue execution windows."
  - title: "Laser Rangefinder Pulse Optimization"
    description: "Minimizing laser trigger shots that penetrate overlapping line-of-sight target envelopes."
weight: 108
---
<!-- All rights reserved to CSRGO DSA -->

Balloons are stuck to a wall. Each `points[i] = [xstart, xend]` gives the horizontal span of one balloon; their heights do not matter.

An arrow fired straight up from position `x` on the floor travels upward forever and pops every balloon whose span satisfies `xstart <= x <= xend`. You can fire as many arrows as you like.

Return *the fewest arrows needed to pop every balloon*.
