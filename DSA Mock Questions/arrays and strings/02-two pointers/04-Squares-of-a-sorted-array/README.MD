# 977. Squares of a Sorted Array

Question can be found [here](https://leetcode.com/problems/squares-of-a-sorted-array/description/)

Given an integer array `nums` sorted in **non-decreasing** order, return *an array of **the squares of each number** sorted in non-decreasing order*.

**Example 1:**

```
Input:nums = [-4, -1, 0, 3, 10]
Output: [0,1,9,16,100]
Explanation: After squaring, the array becomes [16,1,0,9,100].
After sorting, it becomes [0,1,9,16,100].
```

**Solution**:

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        n = len(nums)
        left = 0
        right = n - 1
        my_list = [0] * n
        
        for i in range(n-1,-1,-1):
            if abs(nums[left]) < abs(nums[right]):
                my_list[i] = nums[right] ** 2
                right -= 1
            else :
                my_list[i] = nums[left] ** 2
                left += 1
        return my_list
```

###### Complexity ➡️

- Time :O(n)
- Space :O(n)