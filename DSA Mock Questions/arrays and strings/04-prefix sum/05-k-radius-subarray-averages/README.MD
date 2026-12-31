# K Radius Subarray Averages

Question can be found [here](https://leetcode.com/problems/k-radius-subarray-averages/description/)

You are given a **0-indexed** array `nums` of `n` integers, and an integer `k`.

The **k-radius average** for a subarray of `nums` **centered** at some index `i` with the **radius** `k` is the average of **all** elements in `nums` between the indices `i - k` and `i + k` (**inclusive**). If there are less than `k` elements before **or** after the index `i`, then the **k-radius average** is `-1`.

Build and return *an array* `avgs` *of length* `n` *where* `avgs[i]` *is the **k-radius average** for the subarray centered at index* `i`.

The **average** of `x` elements is the sum of the `x` elements divided by `x`, using **integer division**. The integer division truncates toward zero, which means losing its fractional part.

- For example, the average of four elements `2`, `3`, `1`, and `5` is `(2 + 3 + 1 + 5) / 4 = 11 / 4 = 2.75`, which truncates to `2`.

**Solution**:

```python
class Solution:
    def getAverages(self, nums: list[int], k: int) -> list[int]:

        n = len(nums)
        # build prefix sum 
        prefix =[nums[0]]
        for i in range(1,len(nums)):
            prefix.append(nums[i] + prefix[i-1])
        
        #create return list
        averages = [-1] * n

        #if window size greater than list return averages
        window_size = 2 * k +1
        if window_size > n :
            return averages 

        # Calculate averages for valid indices
        for i in range(k,n-k):
            left_bound = i-k
            right_bound = i+k
            subArraySum = prefix[right_bound] - prefix[left_bound] + nums[left_bound]
            average = subArraySum // window_size
            averages[i] = average

        return averages
```

###### Complexity 

- **Time:** O(n)
- **Space:** O(n)