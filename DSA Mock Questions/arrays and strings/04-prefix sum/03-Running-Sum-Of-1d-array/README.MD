# Running Sum of 1d array

Question can be found [here](https://leetcode.com/problems/running-sum-of-1d-array/description/)

Given an array `nums`. We define a running sum of an array as `runningSum[i] = sum(nums[0]…nums[i])`.

Return the running sum of `nums`.

**Solution**:

```python
class Solution:
    def runningSum(self, nums: list[int]) -> list[int]:
        prefix = [nums[0]]
        for i in range(1,len(nums)):
            prefix.append(nums[i] + prefix[i - 1])
        return prefix
```

###### **Complexity**:

- **Time:** O(n)
- **Space:** O(n)