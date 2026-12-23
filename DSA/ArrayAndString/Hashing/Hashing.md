TARGET DECK: DSA::Array::Hashing


Q:  [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)
A: use of hashing
we have to map a character with new character think of cases if a maps to b then b also maps to a vice versa. So we have to use two map.
<!--ID: 1798053622055-->



Q: [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
A: - Order doesn't matter → sorting possible.
- Repeatedly searching for `x+1` → hashing.
- Starting from every element → repeated work.
- Count only from the beginning of each sequence.
- Beginning identified when `x-1` doesn't exist.
- Extend using `x+1` until missing.
- Iterate over the set to avoid duplicate work.
<!--ID: 1797901777035-->


