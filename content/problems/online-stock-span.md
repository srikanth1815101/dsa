---
title: "Online Stock Span"
date: 2026-10-01T01:23:00+05:30
difficulty: "Medium"
topics: ["Arrays", "Stack", "Monotonic Stack"]
companies: ["Amazon", "Goldman Sachs", "Morgan Stanley"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/OnlineStockSpan/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/OnlineStockSpan/engineering"

hints:
  - "Maintain a monotonic decreasing stack storing pairs of (price, span)."
  - "Pop elements with price less than or equal to current price, accumulating their spans into current span."

youtubeId: ""

solutionUrl: "/solutions/online-stock-span-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(n)"

examples:
  - input: "prices = [100, 80, 60, 70, 60, 75, 85]"
    output: "** `[1, 1, 1, 2, 1, 4, 6]` **"
    explanation: "** - Day 0 (100): span = 1 - Day 1 (80): span = 1 - Day 2 (60): span = 1 - Day 3 (70): 70 >= 60, span = 2 - Day 4 (60): span = 1 - Day 5 (75): 75 >= 60, 70, 60, span = 4 - Day 6 (85): 85 >= 75, 60, 70, 60, 80, span = 6"
  - input: "prices = [10, 20, 30, 40, 50]"
    output: "** `[1, 2, 3, 4, 5]` **"
    explanation: "** Each day's price is strictly higher than all preceding days, so the span spans from day 0 to current day."

constraints:
  - "1 <= prices.length <= 10^5"
  - "1 <= prices[i] <= 10^5"
  - "At most 10^5 calls will be made to calculate the span."
realWorld:
  - title: "Financial Market Momentum Tracking"
    description: "Determining consecutive trading periods where asset prices remained below current levels."
  - title: "Load Balancer Request Burst Analysis"
    description: "Measuring continuous time windows where request arrival rates remained below peak capacity."
  - title: "Temperature Anomaly Detection"
    description: "Identifying historical streaks where sensor temperatures were strictly surpassed by current heatwaves."
weight: 24
---
<!-- All rights reserved to CSRGO DSA -->

A stock's price is recorded once per day. For each day, report its **span**: the number of consecutive days, counting back from and including today, on which the price was no higher than today's price.

- If the four previous prices were `[7, 2, 1, 2]` and today's price is `2`, the span is `4`: today and the three days before it were all at most `2`, and the run stops at `7`.
- If the four previous prices were `[7, 34, 1, 2]` and today's price is `8`, the span is `3`: today, `2` and `1` qualify, and the run stops at `34`.

The array `prices` holds consecutive daily prices. Return the array `spans` of the same length, where `spans[i]` is the span on day `i`.
