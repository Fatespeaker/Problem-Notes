Solved this at MITIT in person

The solution idea was easy to see, but I somehow passed the sample with a wrong initial solution which threw me off (I had a small error in my thought process which upon identifying easily led to the real, similar solution). I don't remember the exact details of this error as I am writing this note over a week later.

I enjoyed this problem. It feels semi-classic except I've never seen this before.

I stored the position of the next occurrence of each breed. Then, I used a segment tree. I queried for the number of cows that have a next occurrence after the next occurrence of the current cow (iterating through array backward). I then subtracted the number of cows after the next occurrence of the current cow breed. This leaves me with the number of cows who have a next breed occurrence outside of the interval but are in the interval themselves. This is equivalent to solving the problem, as it isolates the number of unique cows in the interval.