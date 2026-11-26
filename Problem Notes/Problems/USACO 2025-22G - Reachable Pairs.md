This problem was very easy. I solved it quickly.

My first thought was DSU. There are only remove operations, not add operations, so we can solve the problem "backwards" and continue adding nodes instead of removing them. We will also use a system of "toggling" and "placing".

If a node is marked with a $0$ in $t$, when we add it, we can unite it with all of its adjacent nodes. This node will be initially toggled on, but not placed yet.

If a node is marked with $1$ in $t$, when we add it, we will toggle it on. This node will be initially united with other adjacent nodes marked with $1$ in $t$, toggled off and placed.

If a node is not placed, we don't unite it when uniting a type $0$ node. If a node is toggled off, we subtract 1 for each toggled off node from the size of their component when calculating the result

The result after each step is $\sum \frac{\text{size}(i)(\text{size}(i)-1)}{2}$. This can be handled by only subtracting and re-adding (fixing) for components that are modified in the DSU functions.
