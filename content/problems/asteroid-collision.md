---
title: "Asteroid Collision"
date: 2026-09-27T10:17:00+05:30
difficulty: "Medium"
topics: ["Arrays", "Stack", "Simulation"]
companies: ["Amazon", "Google", "Facebook"]
learningPath: "Advanced"

starterCode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/AsteroidCollision/dsa"
engineeringMode: "https://github.com/CSRGO/dsa-java/tree/main/src/main/java/com/csrgo/problems/advanced/AsteroidCollision/engineering"

hints:
  - "Use a stack to simulate asteroids moving from left to right."
  - "A collision occurs only when an asteroid moving left (negative) encounters an asteroid moving right (positive) at the top of the stack."

youtubeId: ""

solutionUrl: "/solutions/asteroid-collision-solution/"

timeComplexity: "O(n)"
spaceComplexity: "O(n)"

examples:
  - input: "asteroids = [5, 10, -5]"
    output: "[5, 10]"
    explanation: "10 and -5 collide resulting in 10. 5 and 10 never collide because they move in the same direction."
  - input: "asteroids = [8, -8]"
    output: "[]"
    explanation: "8 and -8 collide and destroy each other completely."

constraints:
  - "2 <= asteroids.length <= 10^4"
  - "-1000 <= asteroids[i] <= 1000"
  - "asteroids[i] != 0"

realWorld:
  - title: "Particle Physics Collision Simulation"
    description: "Computational physics engines simulate opposing charged particle annihilations in particle accelerator beams."
  - title: "Network Routing Packet Priority Resolution"
    description: "QoS packet scheduling queues resolve opposing bidirectional packet collisions based on payload priority weights."
  - title: "Traffic Stream Merge Simulation"
    description: "Highway traffic modeling systems resolve vehicle merge conflicts and automated deceleration queues."
---
<!-- All rights reserved to CSRGO DSA -->

The array `asteroids` lists asteroids from left to right along a line. The magnitude of each value is the asteroid's size; a positive sign means it travels right and a negative sign means it travels left. All asteroids move at the same speed.

Simulate what is left once all collisions have happened:
- Only a right-moving asteroid followed later by a left-moving one can collide; asteroids travelling the same way never meet.
- When two collide, the smaller one is destroyed.
- When they are the same size, both are destroyed.

Return the surviving asteroids in their left-to-right order.
