
TARGET DECK: DSA::Array::Binary Search::Purely Binary Search


resources - https://maang.in/courses/Binary-Search-85?tab=overview
main first video notes
binary serach
recoginize
then solve
how to recognize bs
1.sorted possible
2.minimize some optimal value(maxima)
3.maximize some optimal value(minima)
4.counting problem are not bs generally optimization are
5.and high contraints

```c++
//code general for binary search
//in bs remember we are coding such that our search space will be strictly reducing in nature evertime
```



Q: what is stl for num>=x 
A: lower_bound(arr.begin(),arr.end(),x) it will return iterator if need index substract arr.begin()
<!--ID: 1798063076507-->


Q: what is stl for num>x
A: upper_bound(arr.begin(),arr.end(),x)
<!--ID: 1798063076526-->

Q: https://takeuforward.org/practice/dsa/floor-and-ceil-in-sorted-array
A: solve it using vivek method 
<!--ID: 1798140341048-->



Q: [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) [Leetcode 81 Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) 
A: method 1 - first solve it using general method first find the min element index using vivek or any different method then do bs on left part and then right part link using vivek check method - https://leetcode.com/problems/search-in-rotated-sorted-array/submissions/2224229568/
method 2 - solve it using sanket method directly finding the index of target element
here we are diving the space on basis of in which region it is upper or lower part then find the element in sorted region this is best link for the vid- [vid](https://www.youtube.com/watch?v=rkHV8y0V_Yc) 
link- https://leetcode.com/problems/search-in-rotated-sorted-array/submissions/2224236077/
then follow up of what if duplicate elements are present
need to remember if mid == left and right == mid then shrink the space
link - https://leetcode.com/problems/search-in-rotated-sorted-array-ii/submissions/2224238024/ 
<!--ID: 1798148229693-->




Q:  [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) follow up  [154. Find Minimum in Rotated Sorted Array II](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/) 
one more follow-up
https://takeuforward.org/plus/dsa/problems/find-out-how-many-times-the-array-is-rotated
only need to solve how many times the array is rotated then duplicate one 
A: method 1 solve it using vivek method easy hai
link submission - https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/submissions/2224242027/
method 2 take u forward 
link submission- https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/submissions/2224243786/ only these two method are good
follow up one duplicate - https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/submissions/2224245213/ same as target in rotated sorted but think it will failed in one test case see submission if not fig out
<!--ID: 1798148229714-->


Q: [540. Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) 
A: using binary search how will i divide the array into two parts do indexing check and figure out.
src codestorywithmik and striver take u forward
two codes possible but striver i like it
how to find two parts just index them check parity stuff then discard halves.
code
```c++
int singleNonDuplicate(vector<int>& nums) {
        int n=nums.size();
        if(n==1){
            return nums[0];
        }
        if(nums[0]!=nums[1]){
            return nums[0];
        }
        if(nums[n-1]!=nums[n-2]){
            return nums[n-1];
        }
        int left=1;
        int right=n-2;
        while(left<=right){
            int mid=(left+right)/2;
            if(nums[mid]!=nums[mid-1] and nums[mid]!=nums[mid+1]){
                return nums[mid];
            }
            if((mid%2==0 and nums[mid]==nums[mid-1])or
            (mid%2==1 and nums[mid]==nums[mid+1])){
                right=mid-1;
            }
            else{
                left=mid+1;
            }
        }
        return -1;
    }
```
method 2 is using vivek method link for chatgpt https://chatgpt.com/share/6b2d95f8-a884-83ee-b866-d026b92b7e9c
```c++
class Solution {
public:
    bool check(vector<int>& arr, int mid){
        int idx = 2 * mid;
        if(idx == arr.size()-1) return true;
        return arr[idx] != arr[idx+1];
    }
    int singleNonDuplicate(vector<int>& arr){
        int n = arr.size();
        int left = 0, right = n/2;
        int ans = -1;
        while(left <= right){
            int mid = (left + right)/2;
            if(check(arr, mid)){
                ans = mid;
                right = mid-1;
            }
            else{
                left = mid+1;
            }
        }
        return arr[2*ans];
    }
};
```
#PurelyBinarySearch  
<!--ID: 1798149050792-->




 [852. Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) do it own no solution for vivek method what is condition think there is a condition
follow up is this [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/) try vivek method remember default ans kya set karna hai in vivek method when all are 0 then answer wont update think two valid condition for 0000111
try vivek gupta method 
A: https://leetcode.com/problems/find-peak-element/submissions/2004955259/
https://leetcode.com/problems/find-peak-element/submissions/2007659889/
how to divide and how to handle it think do it own
vivek gupta kind of solution
condition arr[mid]>arr[mid+1]
 https://leetcode.com/problems/peak-index-in-a-mountain-array/
 another cases binary search https://leetcode.com/problems/peak-index-in-a-mountain-array/submissions/2007600344/
 #PurelyBinarySearch 





Q Given a sorted array of length n having integers in the range 0,n-2. Every element is present once but only one element is present twice. Find the repeated element. Do in less than O(n).
?
A: for this use binary search source algocamp bs sanket singh
now mid
arr[mid] = = mid-1 if this is true means
answer is left or arr[mid] is answer check a test case why.
gfg article link https://www.geeksforgeeks.org/dsa/find-repeating-element-sorted-array-size-n/
```c++
while(left<=right){
      int mid=(left+right)/2;
      if(arr[mid]==mid-1){
           if(arr[mid]==arr[mid-1]){
              ans=arr[mid];
           }
           right=mid-1;
      }
      else{
           left=mid+1;
      }
}
```
#PurelyBinarySearch 










Q https://maang.in/problems/Bitonic-Array-107 another link https://www.interviewbit.com/problems/search-in-bitonic-array/  this time solve it using maang link own
Statement
Given a bitonic array AA consisting of NN integers and an integer QQ. In each query, you will be given an integer KK, find the positions of KK in AA. Integer KK exists in AA.
A bitonic array is a sequence with A[1]<A[2]<A[3]…A[k]>A[k+1]>A[k+2]…>A[N]A[1]<A[2]<A[3]…A[k]>A[k+1]>A[k+2]…>A[N] for some 1≤K≤N1≤K≤N.
input
The first line contains TT, the number of test cases (1≤T≤100001≤T≤10000). For each test case, the first line contains two space separated integers N,QN,Q where 1≤N≤1051≤N≤105, 1≤Q≤1061≤Q≤106. The second line contains NN space-separated integers A1,A2,…,ANA1​,A2​,…,AN​ where −109≤Ai≤109−109≤Ai​≤109. The next QQ lines each contain an integer KK, where −109≤K≤109−109≤K≤109. Sum of NN and QQ across all test cases ≤106≤106.
For each test case print the positions of KK in AA in sorted order in a new line. **Positions are 1-indexed.**
constraint
1≤T≤10000 1≤N≤1051≤N≤105 1≤Q≤1061≤Q≤106 −109≤Ai,K≤109−109≤Ai​,K≤109 Sum of NN and QQ across all test cases ≤106≤106
A: find the peak (maximum) element of the bitonic array using binary search. Then for each query KK, perform binary search on the increasing left part and the decreasing right part. For the sample, positions of queried values are printed (1-indexed).
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
bool check(int mid,vector<int> &arr){
    if(mid+1>=arr.size()) return 1;
    if(arr[mid]>=arr[mid+1])return 1;
    return 0;
}
void myf() {
    int n,q;cin>>n>>q;
    vector<int> v(n);
    for(int i=0;i<n;i++){
        cin>>v[i];
    }
    int left=0;
    int right=n-1;
    int ans1=-1;
    while(left<=right){
        int mid=right+(left-right)/2;
        if(check(mid,v)){
            ans1=mid;
            right=mid-1;
        }
        else{
            left=mid+1;
        }
    }
    int miniindx=ans1;
    while(q--){
        int k;cin>>k;
        int left1=0;
        int right1=miniindx-1;
        vector<int> ans;
        while(left1<=right1){
            int mid=right1+(left1-right1)/2;
            if(v[mid]==k) {
                ans.push_back(mid+1);
                break;
            }
            if(v[mid]>k){
                right1=mid-1;
            }
            else{
                left1=mid+1;
            }
        }
        int left2=miniindx;
        int right2=n-1;
        while(left2<=right2){
            int mid=right2+(left2-right2)/2;
            if(v[mid]==k) {
                ans.push_back(mid+1);
                break;
            }
            if(v[mid]>k){
                left2=mid+1;
            }
            else{
                right2=mid-1;
            }
        }
        sort(ans.begin(),ans.end());
        for(auto it:ans){
            cout<<it<<" ";
        }
        cout<<endl;
    }
}
int32_t main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int t;
    t=1;
    cin>>t;
    while(t--) {
        myf();
    }
    return 0;
}
```
#PurelyBinarySearch































