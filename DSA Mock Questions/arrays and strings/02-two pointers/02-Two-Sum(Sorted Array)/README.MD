# Two Sum(Sorted Array)

Question can be found [here](https://www.hellointerview.com/learn/code/two-pointers/two-sum)

Given a **sorted array** of integers nums, determine if there exists a pair of numbers that sum to a given target.

**Example 1**:

Input:

```
nums = [1,3,4,6,8,10,13]
target = 13
```

**Solution**:

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> bool:
        left = 0
        right = len(nums) - 1
        while left < right:
            curr = nums[left] + nums[right]

            if curr == target:
                return True
            elif curr > target:
                right -= 1
            elif curr < target:
                left += 1
        return False
```

###### Complexity ➡️

- **Time** : O(n)
- **Space** : O(1)