# System design에서 활용되는 Algorithm
> Sliding Window, Two Pointers, Two Heaps, backtracking, Breadth-First Search (BFS), Depth-First Search (DFS), Topological Sort, Merge Intervals, Trie (Prefix Tree), Union-Find (Disjoint Set), Flood Fill, Segment Tree

## Sliding Window

Sliding window pattern은 array나 list를 순회하면서 “window”(다수개 elements) elements을 추적하여 해결하는데 사용되는 기술이다.
sliding window의 window는 고정된 크기 또는 특정 조건에 따라 확장되거나 축소될 수 있는 가변 크기도 가능합니다. 슬라이딩 윈도우 패턴의 주요 목표는 window를 minimizing 혹은 maximizing하여 요소들의 합이나 unique elements의 갯수와 같은 최적의 솔루션을 찾는 것입니다.

![image](https://github.com/low-hill/Knowledge/assets/6086626/df3603c9-840e-44b1-abf9-dd8ab3486430)



Reference

* [I Wish I Knew These 12 Algorithms and Their Applications Before the System Design Interview](https://levelup.gitconnected.com/i-wish-i-knew-these-12-algorithms-and-their-applications-before-the-system-design-interview-5fb7fa8b1177)