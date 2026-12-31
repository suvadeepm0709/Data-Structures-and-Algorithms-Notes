# Longest Subarray with Sum at Most k

**Question**:

Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`.

Example:

`k = 8` , `nums = [3,1,2,7,4,2,1,1,5]`, Output : `4`

Function defination :

```python
def find_length(nums, k):
```

**Solution**:

```python
def find_length(nums, k):
    # curr is the current sum of the window
    left = curr = ans = 0
    for right in range(len(nums)):
        curr += nums[right]
        while curr > k:
            curr -= nums[left]
            left += 1
        ans = max(ans, right - left + 1)
    
    return ans

```

###### Complexity ➡️

- Time  :O(n)
- Space :O(1)
