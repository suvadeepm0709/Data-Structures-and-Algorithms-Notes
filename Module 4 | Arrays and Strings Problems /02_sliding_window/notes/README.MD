# Sliding Window

## The Sliding Window Pattern

### Subarrays

- Given an array, a **subarray** is a contiguous section of the array. All the elements must be adjacent to each other in the original array and in their original order

### Valid Subarrays

- What makes a subarray valid ?
  - A constraint metric. This is an attribute of a subarray. - For example, the sum of the subarray, the number of unique elements in the subarray, the frequency of a specific element, etc.
  - A numeric restriction on the constraint metric.
- Example ➡️
  - let's say a problem declares a subarray is valid if it has a sum less than or equal to `10`. The constraint metric here is the sum of the subarray, and the numeric restriction is `<= 10`. A subarray is considered valid if its constraint metric conforms to the numeric restriction, i.e., the sum is less than or equal to `10`

### Solving Problems with sliding window 

- subarray + valid ➡️ think of sliding window
- Type A Problems ➡️ best valid subarray , example : **longest** valid subarray
- Type B Problems ➡️ Number of valid Subarrays

### The algorithm 

```python
def fn(arr):
    left = 0

    for right in range(len(arr)):
        # Do some logic to "add" arr[right] to the window

        while WINDOW_IS_INVALID:
            # Do some logic to "remove" arr[left] from the window
            left += 1

        # Do some logic to update the answer
```

## Type A Problems

**Q1**: Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`

```python
def findLength(nums, k):
```

**Solution**:

```python
def findLength(nums, k):
    # curr is the current sum of the window
    left = 0
    curr = 0
    ans = 0

    for right in range(len(nums)):
        curr += nums[right]

        while curr > k:
            curr -= nums[left]
            left += 1

        ans = max(ans, right - left + 1)

    return ans
```

Time : O(n)

Space :O(1)

**Q2**: You are given a binary string `s` (a string containing only `"0"` and `"1"`). You may choose up to one `"0"` and flip it to a `"1"`. What is the length of the longest substring achievable that contains only `"1"`?

For example, given `s = "1101100111"`, the answer is `5`. If you perform the flip at index `2`, the string becomes `1111100111`.

```python
def findLength(s):
```

**Solution**:

```python
def findLength(s):
    # curr is the current number of zeros in the window
    left = 0
    curr = 0
    ans = 0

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

- Time and Space Complexity :
  - Time : O(n)
  - Space :O(1)

## Type B Problems

**Number of subarrays**:

- Number of subarrays that fit some constraint = right - left + 1

**Q3**:[713.Subarray Product Less than K ](https://leetcode.com/problems/subarray-product-less-than-k/description/)

You are given an array of integers `nums` and an integer `k`.

Return the number of contiguous subarrays where the **product** of all the elements in the **subarray** is **strictly less** than `k`.

**Solution**:

```python
def numSubarrayProductLessThanK(nums, k):
    if k <= 1:
        return 0

    ans = 0
    left = 0
    curr = 1

    for right in range(len(nums)):
        curr *= nums[right]

        while curr >= k:
            curr //= nums[left]
            left += 1

        ans += right - left + 1

    return ans
```

Time : O(n)

Space :O(1)