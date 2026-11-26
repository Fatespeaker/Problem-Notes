Rating: 2200

Mindsolved this in about 10 minutes? I think that this is a good problem. 
Took very little to code, but 40 minutes optimizing...

I originally thought the problem asked for sum of product of two paths, so I thought binary lifting. I then realized this was not what the statement was asking.

My first thought was that it would use a trick similar to HLD where the method of the procedure allows for a log factor. The line mentioning $u$ and $v$ being on the same height led me to consider simply storing solutions for each pair. Upon further consideration, I realized this solution would actually work in $O(n \sqrt n)$. 
