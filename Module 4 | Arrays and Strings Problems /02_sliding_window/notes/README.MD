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

### 7. Solving Problems with Sliding Window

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

## 9. Why Is Sliding Window Efficient?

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


