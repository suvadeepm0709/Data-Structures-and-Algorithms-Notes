# Sliding Window

### Arrays and Strings 

- Sliding Window works with both arrays and strings because both are iterables.
- The logic is identical for both.
- Examples focus on arrays for brevity.

## Concept

- Sliding Window is a common technique for solving array-related problems.
- It is implemented using **two pointers**.

## Subarrays

- A **subarray** is a contiguous section of an array.
- Elements must be adjacent and maintain their original order.
- A subarray is defined by two indices:
  - **Left bound:** Starting index.
  - **Right bound:** Ending index.
- Another name for a subarray in this context is a **window**.

**Example:** Given `[1, 2, 3, 4]`

| Length | Subarrays                  |
| ------ | -------------------------- |
| 1      | `[1]` , `[2]`,`[3]` ,`[4]` |
| 2      | `[1,2]`,`[2,3]`,`[3,4]`    |
| 3      | `[1,2,3]`,`[2,3,4]`        |
| 4      | `[1,2,3,4]`                |

**Key takeaway:** A sliding window represents a subarray using two pointers: `left` and `right`.

### Valid Subarrays

- A **valid subarray** satisfies a condition defined by the problem.
- Validity consists of two components:
  - **Constraint Metric:** An attribute of the subarray (e.g., sum, unique elements, element frequency).
  - **Numeric Restriction:** The condition the constraint metric must satisfy.

**Example:** A subarray is valid if its sum is `<= 10`.
- Constraint Metric: Subarray sum.
- Numeric Restriction: `<= 10`.

### The Sliding Window Idea

- Maintain two pointers: `left` and `right`, representing the window's boundaries.
- Initially, set `left = right = 0` (first element).
- **Expand:** Increment `right` to add an element to the window.
- **Shrink:** If the window becomes invalid, increment `left` to remove elements from the left until it becomes valid again.
- Continue expanding and shrinking the window as it moves towards the end of the array.

**Key Takeaway:**
- Increment `right` → Expand the window.
- Increment `left` → Shrink the window.
- The window grows until invalid, then shrinks until valid again.

### Sliding Window Example – Longest Valid Subarray

**Problem:** Given a positive integer array `nums` and an integer `k`, find the length of the longest subarray whose sum is `<= k`.

**Example:**
- `nums = [3, 2, 1, 3, 1, 1]`
- `k = 5`

**Algorithm Walkthrough:**

1. Initially, `left = right = 0`, so the window is `[3]`.
2. Expand the window by incrementing `right` until the constraint is broken.
3. The window becomes `[3, 2, 1]`, with sum `6 > k`.
4. Increment `left` to shrink the window. It becomes `[2, 1]`, with sum `3`, which is valid.

**Why Can We Remove the `3` Permanently?**

- All elements in the array are positive integers.
- Adding more elements can only increase the subarray sum.
- Keeping `3` while expanding the window would never produce a valid subarray.
- Therefore, we can permanently discard `3` from future windows.

### Solving Problems with Sliding Window

- When a problem asks you to find valid subarrays, think about **Sliding Window**.
- Common problem types:
  - **Best valid subarray:** Find the best subarray according to a given condition (e.g., longest valid subarray).
  - **Count valid subarrays:** Find the total number of valid subarrays.

## Sliding Window Implementation

### Maintaining the Constraint Metric

- Identify the **constraint metric** (e.g., window sum).
- Maintain a variable `curr` to track the current window sum.
- When adding an element from the right: `curr += nums[right]`.
- When removing an element from the left: `curr -= nums[left]`.
- Both operations take O(1).

**Note:** The window exists logically. We only maintain its boundaries using `left` and `right`, and track its constraint metric using `curr`.

### Moving the Pointers

- Use a `for` loop to move `right` forward and expand the window.
- Use a `while` loop to move `left` forward and shrink the window when invalid.
- For this example, the window is invalid when `curr > k`.

### Updating the Answer

- After the `while` loop, the current window is valid.
- Window length: `right - left + 1`.
- Update the answer using the current window length.

### Implementation

```python
def fn(nums, k):
    left = 0
    curr = 0
    answer = 0

    for right in range(len(nums)):
        curr += nums[right]

        while curr > k:
            curr -= nums[left]
            left += 1

        answer = max(answer, right - left + 1)

    return answer
```

### General Sliding Window Template

```python
def fn(arr):
    left = 0

    for right in range(len(arr)):
        # Add arr[right] to the window

        while WINDOW_IS_INVALID:
            # Remove arr[left] from the window
            left += 1

        # Update the answer
```

## Why Is Sliding Window Efficient?

### Number of Subarrays

- An array of length `n` contains `n(n + 1) / 2` subarrays.
- The number of subarrays decreases by one as their length increases.

$$
1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}
$$

- Any algorithm that examines every subarray takes at least O(n²) time.

### Sliding Window Complexity

- The `right` pointer moves forward at most `n` times.
- The `left` pointer moves forward at most `n` times.
- Maximum total window iterations: `2n`.
- If the logic performed for each window is O(1), the overall time complexity is O(n).

### Why Isn't the Nested While Loop O(n²)?

- Although the `while` loop is nested inside the `for` loop, `left` can only move forward and never exceeds `n`.
- Therefore, the `while` loop executes at most `n` times in total across the entire algorithm.
- It does not execute `n` times for every iteration of the `for` loop.

### Amortized Analysis

- Amortized analysis considers the total cost of operations across the entire algorithm.
- Even if one iteration of the `for` loop requires O(n) shrinking operations, the total number of shrinking operations across all iterations is at most `n`.
- Therefore, the average cost per iteration is O(1).

**Overall Time Complexity:** O(n), assuming O(1) logic per window update.

**Q1**: **Longest Subarray with Sum at most K**: 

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

- **Time:** \[O(n)\]
- **Space:**\[ O(1)\]

**Q2**: **Longest Substring of 1s After Flipping at Most One 0**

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

**Q3**:[Max Consecutive Ones Ⅲ](https://leetcode.com/problems/max-consecutive-ones-iii/description/)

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

## Number of Valid Subarrays

- Sliding Window can also be used to **count the number of valid subarrays**.

### Counting Valid Subarrays

- Consider the current valid window `(left, right)`.
- Fix the right boundary at `right`.
  - The valid subarrays ending at `right` are:
    - `(left, right)`
    - `(left + 1, right)`
    - `(left + 2, right)`
    - ...
    - `(right, right)`
  - Therefore, the number of valid subarrays ending at `right` equals the current window size.

**Formula:**

```math
\text{Number of valid subarrays} = right - left + 1
```

**Q4**:[Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/description/)

You are given an array of integers `nums` and an integer `k`.

Return the number of contiguous subarrays where the **product** of all the elements in the **subarray** is **strictly less** than `k`.

**Solution**:

###### Algorithm ➡️

1. If `k <= 1`, return `0`.
2. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 1` to maintain the current window product.
   - `ans = 0` to count valid subarrays.
3. Iterate through the array using `right`:
   - Multiply `curr` by `nums[right]` to expand the window.
   - While `curr >= k`:
     - Divide `curr` by `nums[left]`.
     - Increment `left` to shrink the window.
   - Add `right - left + 1` to `ans` to count all valid subarrays ending at `right`.
4. Return `ans`.

###### Implementation ➡️

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
        if k <= 1:
            return 0

        ans = left = 0
        curr = 1

        for right in range(len(nums)):
            curr *= nums[right]
            while curr >= k:
                curr //= nums[left]
                left += 1
                
            ans += right - left + 1

        return ans
```



###### Complexity ➡️

- Time :\[O(n)\]
- Space :\[O(1)\]

## Fixed-Size Sliding Window

- Unlike dynamic windows, **fixed-size windows** have a specified length `k`.
- The window always maintains exactly `k` elements.

### Algorithm

1. Build the first window using indices `0` to `k - 1`.

2. Initialise `ans` with the first window's result.
3. Iterate from `i = k` to the end of the array:
   - Add `arr[i]` to the window.
   - Remove `arr[i - k]` from the window.
   - Update `ans`.
4. Return `ans`

### General Template

```python
def fn(arr, k):
    curr = 0

    # Build the first window
    for i in range(k):
        # Add arr[i] to the window

    ans = curr

    for i in range(k, len(arr)):
        # Add arr[i] to the window
        # Remove arr[i - k] from the window

        # Update ans

    return ans
```

**Q5**: [Max Sum Subarray of size K  ](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

Given an array of integers **arr[]** and a number **k**. Return the maximum sum of a subarray of size k

**Solution**:

###### Algorithm ➡️

1. Initialise `curr = 0` to track the current window sum.
2. Build the first window of size `k`:
   - Iterate from index `0` to `k - 1`.
   - Add each element to `curr`.
3. Initialise `ans = curr` to store the maximum window sum.
4. Slide the window through the remaining array:
   - Add the new element `arr[i]` to `curr`.
   - Remove the element leaving the window, `arr[i - k]`, from `curr`.
   - Update `ans` with the maximum of `ans` and `curr`.
5. Return `ans`.

###### Implementation ➡️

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

###### Complexity

-  Time :\[O(n)\]
- Space :\[O(1)\]

**Q6**:[643.Maximum Average Subarray Ⅰ](https://leetcode.com/problems/maximum-average-subarray-i/description/)

You are given an integer array `nums` consisting of `n` elements, and an integer `k`.

Find a contiguous subarray whose **length is equal to** `k` that has the maximum average value and return *this value*. Any answer with a calculation error less than `10-5` will be accepted.

**Solution**:

###### Algorithm ➡️

1. Initialise `curr = 0` to track the current window sum.
2. Build the first window of size `k`:
   - Iterate from index `0` to `k - 1`.
   - Add each element to `curr`.
3. Initialise `ans = curr` to store the maximum window sum.
4. Slide the window through the remaining array:
   - Add the incoming element `nums[i]` to `curr`.
   - Subtract the outgoing element `nums[i - k]` from `curr`.
   - Update `ans` with the maximum of `ans` and `curr`.
5. Return `ans / k` to get the maximum average.

###### Implementation ➡️

```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        curr = 0 
        for i in range(k):
            curr += nums[i]
        ans = curr

        for i in range(k,len(nums)):
            curr += nums[i]
            curr-= nums[i-k]
            ans = max(ans,curr)
        return ans/k
```

###### Complexity ➡️

- Time :\[O(n)\]
- Space : \[O(1)\]

