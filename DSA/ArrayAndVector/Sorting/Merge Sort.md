TARGET DECK: DSA::Array::Sorting::Merge Sort




# merge sort


Q: [912. Sort an Array](https://leetcode.com/problems/sort-an-array/)
A: method1 bruteforce create array put all element of arr1 then arr2 then sort the new
method 2
```c++
vector<int> solve(arr1,arr2){
	int n=arr1.size();
	int m=arr2.size();
	vector<int> ans(n+m,0);
	int i=0,j=0,k=0;
	while(i<n and j<m){
		if(arr1[i]<=arr2[j]){
			ans[k]=arr1[i];
			i++;
			k++;
		}
		else if(arr2[j]<arr1[i]){
			ans[k]=arr2[j];
			j++;
			k++;
		}
	}
	while(i<n){
		ans[k]=arr1[i];
		i++;
		k++;
	}
	while(j<m){
		ans[k]=arr2[j];
		j++;
		k++;
	}
	return ans;
}
```
now for merge lets a f(arr,i,j) this gives sorted array from i to j 0 to n if we want to sort full array
now for merge sort we will divide into two parts
f(arr,0,n/2) and f(arr,n/2,n) merge them return; recursively
```c++
vector<int> solve(vector<int> &nums, int l, int r) {
        if (l == r) return {nums[l]};
        long long mid = (l + r) / 2;
        vector<int> arr1 = solve(nums, l, mid);
        vector<int> arr2 = solve(nums, mid + 1, r);
        vector<int> ans = merge(arr1, arr2);
        return ans;
    }
vector<int> mergeSort(vector<int> &nums) {
        int n = nums.size();        
        return solve(nums,0,n-1);
    }
```
this implementation of merge sort is not in-place
algorithm paradigm
1.bruteforce it has repetition of call
2.greedy
3.dynamic programing we save the repetition of calls
4.divide and conquer there is never repetition of calls(DNC)
*derivation of merge sort complexity imp but not now* 
T(n)=T(n/2)+T(n/2)+O(n) which led to 2T(n/2)+O(n)
for dnc generic is T(N)=A * T(N/B)+f(N)
total time complexity will be n * log2n
space complexity
there are two types of space 1 is call stack and auxiliary space
total space is o(n);
why we only divide the array in to two not more
because the no of operation increases in two it is o(n) but when we do 3 its is 4n/3
imp properties of merge sort
is it stable?? yes it is stable can be unstable if does not include = sign when merging imp
is it in-place ?? no
problem on this merge sort https://codeforces.com/problemset/problem/1324/D
<!--ID: 1797897717481-->



Q:  [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/)
A: upon bruteforce now if i am at index i what i need to the find the elements which are less than based on condition
now we something which gives us sorted element, preserved the knowledge which elemnt appears before or after and allow us to count pair effectively. So divide and conquer
#mergesort
<!--ID: 1797803949561-->

Q: https://takeuforward.org/practice/dsa/count-inversions [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)
A: same as reverse pair way of thinking
in the bruteforce we do comparison for every pair
now how to count multiple inversion with single comparison??? if sorting there we can do
but we cannot sort the full array, use merge sort divide into two parts
if left half is sorted and right half is also sorted now it is easy
<!--ID: 1797804459636-->

Q: [2426. Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/)
A: use of merging
<!--ID: 1797804984144-->




**327. Count of Range Sum**
https://leetcode.com/problems/squares-of-a-sorted-array/ this can also be solve using merging two array try later and other method is two pointer based from two end.
https://www.geeksforgeeks.org/problems/move-all-negative-elements-to-end1813/1

