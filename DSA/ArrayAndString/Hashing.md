TARGET DECK: DSA::Hashing


Q: [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
A: - Order doesn't matter → sorting possible.
- Repeatedly searching for `x+1` → hashing.
- Starting from every element → repeated work.
- Count only from the beginning of each sequence.
- Beginning identified when `x-1` doesn't exist.
- Extend using `x+1` until missing.
- Iterate over the set to avoid duplicate work.
<!--ID: 1797901777035-->


