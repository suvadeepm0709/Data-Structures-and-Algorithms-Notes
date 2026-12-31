# Max Sum Subarray of size K

Question can be found [here](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

Given an array of integers **arr[]** and a number **k**. Return the maximum sum of a subarray of size k.

**Note:** A subarray is a contiguous part of any given array.

**Examples:**

```
Input: arr[] = [100, 200, 300, 400], k = 2
Output: 700
Explanation: arr2 + arr3 = 700, which is maximum.
```

**Solution**:

```python
class Solution:
    def maxSubarraySum(self, arr: list[int], k: int) -> int:
        # code here 
        curr = 0 
        
        for i in range(k):
            curr += arr[i]
        
        ans = curr
        
        for i in range(k,len(arr)):
            curr += arr[i]
            curr -= arr[i-k]
            ans = max(ans,curr)
        return ans
```

###### Complexity ➡️

- Time :O(n)
- Space :O(1)