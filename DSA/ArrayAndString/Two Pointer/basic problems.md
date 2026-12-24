
TARGET DECK: DSA::Two Pointers


Q:  [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)
A: Key observation:
- Instead of moving zeroes right, move non-zero elements left.
- Preserve the relative order of non-zero elements.
**Thought process:**
- One pointer to explore the array.
- Another pointer to track the next available position for a non-zero element.
- Whenever a non-zero element is found, swap and advance the second pointer.
**Where I struggled:**
- Couldn't connect the observation to the two-pointer approach.
**Reusable pattern:**
- In-place filtering + preserving relative order = consider read and write pointers.
<!--ID: 1797434533495-->


Q:  [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
A: think what to do left me unique honge kuch fir right me non unique mix
take mid situation how to proceed and code it.
<!--ID: 1797440939641-->

Q: https://takeuforward.org/practice/dsa/union-of-two-sorted-arrays
A: think in two pointer merging of two sorted array beware of duplicates
code link- [link](https://takeuforward.org/practice/dsa/union-of-two-sorted-arrays?source=planly&plan=fastest-sde&task=43235923&mode=revision&subject=array&tab=submissions&solution=optimal)
<!--ID: 1797443489429-->

Q: https://takeuforward.org/practice/dsa/intersection-of-two-sorted-arrays
A: think of two pointers
<!--ID: 1797444143212-->

Q: [15. 3Sum](https://leetcode.com/problems/3sum/)  [18. 4Sum](https://leetcode.com/problems/4sum/) 
A: method 1 bruteforce
method 2 optimize
method 3 optimal use of two pointer
<!--ID: 1797773568640-->

Q: [75. Sort Colors](https://leetcode.com/problems/sort-colors/)
A: use of pointers u knw but how to implement it
think of unprocessed and correct order gpt link https://chatgpt.com/share/6b2d6482-8c2c-83ee-9764-406fda4ccbe3
lets unprocess region be from k to l then intialize and check for 0000 1111 unprocesses and 222
check are they satisfying or not
like 000000 1111 (unprocessed) 222222
```c++
[0, i-1]    // Zeros
[i, k-1]    // Ones
[k, l]      // Unprocessed
[l+1, n-1]  // Twos
here try to substitiute the value 0
we get valid will be 0 to n-1
so we get i=0,k=0 and l=n-1
```
<!--ID: 1797774354680-->

Q: [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)
A: method 1 user merging of two array using another array
method 2 first transfer the the element which should not be in nums2 to nums2 then sort both of them it is simply copy the nums2 ele in place of 0 and then sort.
method 3 use of three pointer.
we have to put elements in place of 0 right when everything is place it will be in sorted order
how can we place elements in 0 from last or from mid, so first find the largest element and put in the last index and do it again and again.
<!--ID: 1797897361465-->








---------------------------------------------------------



Q [2540. Minimum Common Value](https://leetcode.com/problems/minimum-common-value/) 
solve it first using bruteforce,
then using hash set
using binary search
using most optimize two pointer
A: simple code u can do
#MapSetSTL #BinarySearch #TwoPointers #OptimizeTwoPointers


Q https://www.geeksforgeeks.org/problems/equal-to-product3836/1
try to solve it all method 1 bruteforce, mapsetstl, two pointers keep in mind the conversion issue of int long
A: It is very easy
#MapSetSTL #TwoPointers 



Q [977. Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) 
only think of O(n) solution not bruteforce stuck how will i implement it
A: number is sorted how will we account for negative number take i and j in front and last index jo bhi bada hoga usko ans me store karlo two pointer.
submission 1- https://leetcode.com/problems/squares-of-a-sorted-array/submissions/2007690510/
#TwoPointers #OptimizeTwoPointers 



Q [2161. Partition Array According to Given Pivot](https://leetcode.com/problems/partition-array-according-to-given-pivot/)
A: simple solution use of two pointer easy if not able to do see the solution 
Submission - https://leetcode.com/problems/partition-array-according-to-given-pivot/submissions/2048160113/?envType=daily-question&envId=2026-06-27
#TwoPointers #OptimizeTwoPointers 




