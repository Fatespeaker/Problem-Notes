This problem was funny. I made a dumb guess in the airport which is incorrect but passes all cases.

My AC relies on the fact that in an optimal solution the number of left to right transitions is minimized (or almost minimum). So I just did a trivial DP and reversed the array between operations. The cost to travel forward to index $i$ solely depends on some other position and its dp value. We know for $(i, j)$ cost is $i-j+1+dp[j]$ so we can minimize $dp[j]-j$ for each breed. Let's call this $bdp[b]$ for breed $b$. $\text{dp}[i]=$ minimum over all breeds $b$ $bdp[b]$+i+1. 

Then I just reversed it and recalculated the DP K times. Initially I had a continue statement if $dp[i]$ was already found, failing 2 tests. I deleted it and got AC.