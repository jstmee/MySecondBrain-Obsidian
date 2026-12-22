


what is sorting
sorting is not just about arranging data in increasing order. Instead, it is defined as arranging data in a **particular permutation** or order based on specific requirements (such as price, rating, or custom arrangements).

now what is the worth way to sort the array in increasing manner
 true **brute force solution** is to generate all possible **n! (n factorial)** permutations of the data and then filter for the desired order.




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