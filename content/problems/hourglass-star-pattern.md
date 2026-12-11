---
title: "Hourglass Star Pattern"
date: 2026-09-24T23:45:00+05:30
difficulty: "Easy"
topics: ["Patterns", "Loops"]
companies: ["TCS", "Wipro", "Accenture"]
learningPath: "Basic"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/HourglassStarPattern/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/basic/HourglassStarPattern/engineering"

hints:
  - "The top half is hollow beneath a solid top lid: row 1 has n stars, while rows 2 to mid - 1 have stars at col i and col n - i + 1."
  - "The waist at row mid has a single star, and the bottom half (rows mid + 1 to n) forms a solid filled pyramid."

youtubeId: ""

solutionUrl: "/solutions/hourglass-star-pattern-solution/"

timeComplexity: "O(n^2)"
spaceComplexity: "O(n^2)"

examples:
  - input: "n = 7"
    output: "*\t*\t*\t*\t*\t*\t*\n\t*\t\t\t\t*\n\t\t*\t\t*\n\t\t\t*\n\t\t*\t*\t*\n\t*\t*\t*\t*\t*\n*\t*\t*\t*\t*\t*\t*\n"
    explanation: "For n = 7, row 1 is a solid line of 7 stars. Rows 2 and 3 are hollow diagonals, row 4 is the central waist, and rows 5-7 form a filled pyramid base."
  - input: "n = 5"
    output: "*\t*\t*\t*\t*\n\t*\t\t*\n\t\t*\n\t*\t*\t*\n*\t*\t*\t*\t*\n"
    explanation: "For n = 5, row 1 has 5 stars, row 2 has stars at columns 2 and 4, row 3 has 1 star, row 4 has 3 stars, and row 5 has 5 stars."

constraints:
  - "1 <= n <= 99"
  - "n is an odd integer"
  - "Stars in each row must be separated by a tab character (`\\t`)."
  - "Each row must conclude with a newline character (`\\n`) without trailing tabs."

realWorld:
  - title: "Terminal Loading Spinners"
    description: "ASCII status animations and terminal process indicators render progressive hourglass glyph frames during long-running builds."
  - title: "Optical Funnel Aperture Simulation"
    description: "Simulating light cone convergence through narrow pinhole apertures and bilateral beam collimation in optical simulations."
  - title: "Two-Chamber Fluid Flow Modeling"
    description: "Visualizing particulate draining and two-chamber reservoir emptying dynamics across discrete time-step grid displays."
---
<!-- All rights reserved to CSRGO DSA -->

Print an hourglass made of stars, `n` rows tall, where `n` is odd.

### Pattern Rules
1. `n` is always an odd positive integer, and the narrow waist is row `mid = n / 2 + 1`.
2. Row `1` is a full line of `n` stars (`*`) separated by tabs (`\t`).
3. Rows `2` to `mid - 1` form the hollow upper bulb: row `i` starts with `i - 1` tabs (`\t`), has a star at column `i`, then `n - 2 * i + 1` tabs, then a second star at column `n - i + 1`.
4. Row `mid` has `mid - 1` leading tabs and then one star (`*`).
5. Rows `mid + 1` to `n` form a solid lower bulb: row `i` starts with `n - i` tabs and then has `2 * (i - mid) + 1` tab-separated stars.
6. End each row with a newline (`\n`), with no trailing tabs.
