The need for this proof arises from the use of `primify()` in RSA key generation.

## What `primify()` does
It takes a number sampled from a uniform distribution between 0 and 2<sup>q</sup>-1 (q is an integer around 1024), and returns a number that is not divisible by 2 or 3.

## What needs to be proven
This process is equivalent to sampling from a uniform distribution over only numbers not divisible by 2 or 3.

## Proof
Consider the cases for n modulo 6:

n mod 6            | 0 | 1 |    2     |    3     |    4     | 5
:-----------------:|:-:|:-:|:--------:|:--------:|:--------:|:-:
`primify(n)`       |n⊕1|n⊕0|   n⊕3    |   n⊕2    |   n⊕7    |n⊕0
equivalent         |n+1| n |n+3 OR n-1|n+2 OR n-2|n+7 OR n-5| n
`primify(n)` mod 6 | 1 | 1 | 1  OR  5 | 5  OR  1 |    5     | 5

All the ORs in the table refer to a 50/50 split depending on the value of a single bit in n.

We can see that `primify(n)` mod 6 is evenly distributed between 1 and 5. Additionally, these transformations are white noise modulo any prime other than 2 or 3, because the cases for n mod 6 are distributed (almost) evenly over n mod that prime. This stems from n being likely very large. This means the distribution of `primify(n)` is indeed (almost) uniform - it remains to prove that the range of values is correct.

Consider the 6 smallest and 6 largest possible values of n to see this.