# Minimum Value to Get Positive Step by Step Sum

Question can be found [here](https://leetcode.com/problems/minimum-value-to-get-positive-step-by-step-sum/description/)

Given an array of integers `nums`, you start with an initial **positive** value *startValue**.*

In each iteration, you calculate the step by step sum of *startValue* plus elements in `nums` (from left to right).

Return the minimum **positive** value of *startValue* such that the step by step sum is never less than 1.

**Solution**:

```python
def minStartValue(nums):
    minVal = 0
    total = 0

    for i in range(len(nums)):
        total += nums[i]
        minVal = min(minVal, total)

    return 1 - minVal
```

###### Key Observation

- Track the **minimum prefix sum** because the starting value must be large enough to prevent any running sum from dropping below `1`.
- `1 - minVal` gives the smallest valid starting value.

###### Complexity

- **Time:** O(n)
- **Space:** O(1)