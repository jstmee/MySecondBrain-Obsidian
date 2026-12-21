


what is sorting
sorting is not just about arranging data in increasing order. Instead, it is defined as arranging data in a **particular permutation** or order based on specific requirements (such as price, rating, or custom arrangements).

now what is the worth way to sort the array in increasing manner
 true **brute force solution** is to generate all possible **n! (n factorial)** permutations of the data and then filter for the desired order.

## selection sort

think of sorted region and unsorted region
at any point (sorted region) (unsorted region)
here the sorted region max element is less than the the min element in the unsorted region
think how to expand the sorted region
simple is to find the mini element and swap it the next element and the sorted region expand
```c++
void selection_sort(vector<int> &arr){
	int n=arr.size();
	for(int i=0;i<n;i++){
		int min_idx=get_min(arr,i);// return the mini element from i to end of the array
		swap(arr[i],arr[min_idx]);
	}
}
```
*time complexity* is 
o(n^2)  worth case
even if we give a sorted array we will still find the min element hence best vase is also o(n^2)
average is o(n^2)
space o(1)
swapping happens at max n times why?? think easy very good part
comparison is of o(n^2) it is *comparison based sort* 
in place selection sort
stability in sorting algorithm based on initial order same or different if there are same number present. they must retain the previous relative order.
so selection sort stable or not  ans is no it is not stable
can we make it stable?? yes we can by doing sifting one by one(instead of direct swaping we have to do shifting this me make it similar toh other sorting algo) but its swapping will increase
we can use selection sort where swap operations are heavy.eg heavy files


# bubble sort
think of unsorted region left side and  sorted region right side
here m
axi el or left side is less than the max element on right side
adjacent swap
in every iteration bubble up the maxi element its correct pos
now no of comp is o(n^2) and also swapping is also o(n^2) in worth case but not in best case(think in sorted array and decreasing array)
dry run best case is o(n) rest is o(n^2)
it is in-place algo
stability???? yes due to adjacent swapping
bad is n^2 swap
```c++
vector<int> bubbleSort(vector<int>& nums) { 
        int n = nums.size();
        for (int i = 0; i < n; i++) {
            bool check = false;
            for (int j = 0; j < n - i - 1; j++) {
                if(nums[j]>nums[j+1]){
                    swap(nums[j],nums[j+1]);
                    check=true;
                }
            }
            if(check==false) break;
        }
        return nums;
    }
```
can we implement bubble sort using recursion without any loops how:
solve lets f(arr,k) this function pushes the kth element to its correct sorted position lets implement this
```c++
f(arr,k){
    if(k==0) return;
	for(int i=0;i<k;i++){
		if(arr[i]>arr[i+1]){
			swap(arr[i],arr[i+1]);
		}
	}
	f(arr,k-1);
}
// lets puts i inside the recursive function
f(arr,k,i){
	if(k==0) return;
	if(i==k){
		f(arr,k-1,0);
		return;
	}
	swap(arr[i],arr[i+1]);
	f(arr,k,i+1);
}
```
question, given an array of integers if size n, return kth largest element(n<=1e5,k<=1e2) solve it via bubble sort(kth order statistics problems)
in original bubble sort if we do 1 time we gets 1st largest element similar we do for n-1 times to fully sort the array, so for the kth largest element we will this for k times


# insertion sort

left sorted region           right unsorted region
now from right unsorted region we pick first element and find the correct position in left sorted region and push that there one by one and repeat.
pick one element from the unsorted part and put in the sorted part correct one do not swap just shift the elements that is push the element
another situation
left hand you have sorted card except one         on right hand u have that left card that is putting the card in correct pos is the insertion shift he cards to find the leftover card we don't do swap because swaping does 3 parts that's why we only shift
```c++
/*
4 2 6 4 3 6 1

*/
solve(arr){
	int n=arr.size();
	for(int i=1;i<n;i++){
		int currel=arr[i];
		for(int j=i-1;j>=0;j--){
			if(arr[j]>currel){
				arr[j+1]=arr[j];
			}
			else{
				break;
			}
		}
		arr[j+1]=currel;
	}
}
```
best case o(n) rest o(n^2)
in-place algo and stability yes


# merge sort
quest merge two sorted array
 [912. Sort an Array](https://leetcode.com/problems/sort-an-array/)
method1 bruteforce create array put all element of arr1 then arr2 then sort the new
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



# quicksort
randomized algorithm
random index
then we have to make the in-place array where left of random index is less than that element and right side is greater than that element
partition algorithm
```c++
int partition(arr,l,r,pi){
	int pivot=arr[pi];//random element
	//now what we have to do is left of pivote should be less than pivot and right should be greater.
	swap(arr[r],arr[pi]);//swap to the last element
	int m=l;
	for(int i=l;i<=r-1;i++){
		if(arr[i]<pivot){
			swap(arr[m],arr[i]);
			m++;
		}
	}
	swap(arr[m],arr[r]);
	return m;
}
void solve(arr,l,r){
	if(l>r) return;
	int pi=gerrandom(r,l);
	int idx=partition(arr,l,r,pi);
	solve(arr,l,x-1);
	solve(arr,x+1,r);
}
void quick_sort(arr){
	solve(arr,0,arr.size()-1);
}
```