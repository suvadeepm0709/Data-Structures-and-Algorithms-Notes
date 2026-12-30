# Sliding Window(Anki Deck)

**Q1**: Longest Subarray with Sum at Most k 

Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`. 

Example:

`k = 8` , `nums = [3,1,2,7,4,2,1,1,5]`, Output : `4`

Function defination : 

```python
def find_length(nums, k):
```

**Solution**:

###### Algorithm ➡️

1. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 0` to maintain the current window sum.
   - `ans = 0` to store the maximum window length.
2. Iterate through the array using `right`:
   - Add `nums[right]` to `curr` to expand the window.
   - While `curr > k`:
     - Subtract `nums[left]` from `curr`.
     - Increment `left` to shrink the window.
   - Update `ans` with the maximum window length: `right - left + 1`.
3. Return `ans`.

###### Implementation ➡️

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

- **Time:** O(n)
- **Space:** O(1)

---

**Q2:Longest Substring of 1s After Flipping at Most One 0**

Flip at most 1 0s: You are given a binary string `s` (a string containing only `"0"` and `"1"`). You may choose up to one `"0"` and flip it to a `"1"`. What is the length of the longest substring achievable that contains only `"1"`?

For example, given `s = "1101100111"`, the answer is `5`. If you perform the flip at index `2`, the string becomes `1111100111`.

Function Definition: 

```python
def find_length(s):
```

**Solution**:

###### Algorithm ➡️

1. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 0` to track the number of zeros in the window.
   - `ans = 0` to store the maximum window length.
2. Iterate through the string using `right`:
   - If `s[right] == "0"`, increment `curr`.
   - While `curr > 1`:
     - If `s[left] == "0"`, decrement `curr`.
     - Increment `left` to shrink the window.
   - Update `ans` with the maximum window length: `right - left + 1`.
3. Return `ans`.

###### Implementation ➡️

```python
def find_length(s):
    # curr is the current number of zeros in the window
    left = curr = ans = 0 
    for right in range(len(s)):
        if s[right] == "0":
            curr += 1
        while curr > 1:
            if s[left] == "0":
                curr -= 1
            left += 1
        ans = max(ans, right - left + 1)
    
    return ans
```

###### Complexity ➡️

- Time : \[O(n)\]
- Space :\[O(1)\]

---

**Q3**: [Max Consecutive Ones Ⅲ](https://leetcode.com/problems/max-consecutive-ones-iii/description/)

Given a binary array `nums` and an integer `k`, return *the maximum number of consecutive* `1`*'s in the array if you can flip at most* `k` `0`'s.

**Solution**:

###### Algorithm ➡️

1. Initialise `left = 0`, `curr = 0` and `ans = 0`.
2. Iterate through the array using the `right` pointer.
3. If `nums[right] == 0`, increment `curr` to count the zero.
4. While `curr > k`:
   - If `nums[left] == 0`, decrement `curr`.
   - Increment `left` to shrink the window.
5. Update `ans` with the maximum window length: `right - left + 1`.
6. Return `ans`.

###### Implementation ➡️

```python
class Solution:
    def longestOnes(self, nums: list[int], k: int) -> int:
        left = 0 
        curr = 0
        ans = 0 

        for right in range(len(nums)):
            if nums[right]==0:
                curr += 1
            while curr > k :
                if nums[left] == 0 :
                    curr -= 1
                left += 1
            ans = max(ans,right - left + 1)
        return ans
        
```

###### Complexity ➡️

- Time : \[O(n)\]
- Space : \[O(1)\]

---

