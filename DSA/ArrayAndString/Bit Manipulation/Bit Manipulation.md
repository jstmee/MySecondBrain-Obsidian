
TARGET DECK: DSA::Array::Bit Manipulation


Q: https://takeuforward.org/practice/dsa/find-the-repeating-and-missing-number  [260. Single Number III](https://leetcode.com/problems/single-number-iii/)
A: method1 bruteforce is easy no need to do it
method 2 is xor spliting
how to think, first for xor try to eliminate all other numbers, if we xor nums element and xor 1ton we get A ^ B, now to find the individual element as the A and B are different numbers so there will be one set bit they different now we have to seperate them somehow and use xor.
so on basis of set bit seperate the element from nums and all element from 1 to n this way A will be in different group and B will be in different group now all the other elements appears two times so they will be eliminated.
more question on this thing  [260. Single Number III](https://leetcode.com/problems/single-number-iii/) same way it can also be solved.
<!--ID: 1797897361443-->
