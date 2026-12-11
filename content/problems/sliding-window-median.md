---
title: "Sliding Window Median"
date: 2026-10-01T01:57:00+05:30
difficulty: "Hard"
topics: ["Heap", "Sliding Window"]
companies: ["Amazon", "Google", "Facebook"]
learningPath: "Mastery"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/SlidingWindowMedian/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/mastery/SlidingWindowMedian/engineering"

hints:
  - "Maintain two heaps: a Max-Heap for the lower half and a Min-Heap for the upper half, with lazy deletion for elements falling out of the window."
  - "Balance the heaps so that the lower half has equal to or one more element than the upper half to read the median in O(1) time."

youtubeId: ""

solutionUrl: "/solutions/sliding-window-median-solution/"

timeComplexity: "O(n log k)"
spaceComplexity: "O(k)"

examples:
  - input: "nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3"
    output: "[1.00000, -1.00000, -1.00000, 3.00000, 5.00000, 6.00000]"
    explanation: "Window position Median"
  - input: "nums = [1, 2, 3, 4, 2, 3, 1, 4, 2], k = 3"
    output: "[2.00000, 3.00000, 3.00000, 3.00000, 2.00000, 3.00000, 2.00000]"
    explanation: "Result is [2.00000, 3.00000, 3.00000, 3.00000, 2.00000, 3.00000, 2.00000]."

constraints:
  - "1 <= k <= nums.length <= 10^5"
  - "-2^31 <= nums[i] <= 2^31 - 1"
  - "The median is the middle value in the sorted sliding window (or the mean of two middle values)."
realWorld:
  - title: "High-Frequency Algorithmic Volatility Smoothing"
    description: "Calculating real-time sliding median bid-ask spreads to filter out flash-crash microstructural anomalies."
  - title: "Sensor Signal Noise Filtering (Median Filter)"
    description: "Removing salt-and-pepper noise from digital camera sensor pixel streams using a sliding median window."
  - title: "Network Round-Trip Time Latency Tracking"
    description: "Computing rolling 99th percentile and median packet transit times in TCP congestion control estimators."
weight: 58
---
<!-- All rights reserved to CSRGO DSA -->

The **median** of a sorted list is its middle value. When the list has an even length there are two middle values, and the median is their average.

- For `arr = [2, 3, 4]`, the median is `3.0`.
- For `arr = [1, 2, 3, 4]`, the median is `(2 + 3) / 2 = 2.5`.

A window covering `k` consecutive elements of the integer array `nums` starts at the left end and moves one position to the right at a time. Return the median of the window at every position. Answers within $10^{-5}$ of the exact value are accepted.
