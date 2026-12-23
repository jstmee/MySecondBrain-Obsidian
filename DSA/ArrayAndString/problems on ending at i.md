
https://leetcode.com/problems/maximum-product-subarray/description/ 
### **Thought process (Brute force → Optimal)**

1. Brute force generates every subarray and calculates its product — O(n²).
2. Instead of generating all subarrays, think about the **maximum product of subarrays ending at index** `i`.
3. Like Kadane's algorithm, either start a new subarray or extend the previous one.
4. However, maintaining only the maximum product fails because multiplying by a negative number can turn the minimum product into the maximum product.
5. Therefore, maintain both the maximum and minimum products ending at the previous index.