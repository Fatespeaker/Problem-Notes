This problem was fairly simple. The main observation is that if we are connecting some node to another node and have two nodes with the same $y$ on the same side, it is never optimal to connect our node to the one with the further $x$. This is because it will always be less costly to connect our current node to the closer node, then connect the closer node to the further node.

So for each node, we can push edges between itself and the closest node of each height (since $y\leq10$) on the left and right. Then we can build a MST to calculate the total weight

Errors:
- Forgot to type sorting line
