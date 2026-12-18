Reminded me of [[USACO 2025-22G - Reachable Pairs]].

Thought of DSU right away. We can sort by the review score, then one by one add items and track the result with each update. Use DSU + sets to store the set of sources in each component. Then we pick the largest result among all components existing at some point in time (online).