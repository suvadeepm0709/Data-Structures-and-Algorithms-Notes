# Prefix Sum

- Prefix Sum is a technique used on arrays (usually containing numbers).
- Create an array `prefix` where `prefix[i]` stores the sum of all elements from index `0` to index `i` (inclusive).

**Example:**

```python
nums = [5, 2, 1, 6, 3, 8]

prefix = [5, 7, 8, 14, 17, 25]
```

## Subarray Prefix

- A subarray starting at index `0` is called a **prefix** of the array.
- A prefix sum represents the sum of all elements in each prefix.

## Range Sum Query

- Prefix sums allow us to find the sum of any subarray in O(1).
- To calculate the sum from index `i` to index `j` (inclusive):

**Formula:**

```math
\text{sum}(i,j) = prefix[j] - prefix[i-1]
```



Alternatively, to avoid the out-of-bounds case when `i = 0`:





```math

\text{sum}(i,j) = prefix[j] - prefix[i] + nums[i]

```

## Why Does It Work?

- `prefix[i - 1]` stores the sum of all elements before index `i`.
- Subtracting it from `prefix[j]` removes all elements before index `i`.
- The remaining sum contains exactly the elements from index `i` to index `j`.

## Building a Prefix Sum

- Initialise `prefix` with the first element of `nums`.
- Iterate through `nums` starting from index `1`.
- Add the current element to the last element of `prefix`.
- Append the resulting sum to `prefix`.

**Pseudocode:**

```python
prefix = [nums[0]]

for i in range(1, len(nums)):
    prefix.append(nums[i] + prefix[len(prefix) - 1])
```

### Why Does This Work ? 

- `prefix[len(prefix) - 1]` represents the sum of all elements before the current index `i`.
- Adding `nums[i]` gives the cumulative sum up to the current index.
- Append this sum to `prefix` and continue to the next element.

## Prefix Sum as Pre-processing

- Building a prefix sum takes O(n) time.
- Once built, all future subarray sum queries take O(1) time.
- This can improve an algorithm's time complexity by a factor of O(n).

### Pre-processing

- Pre-processing involves storing pre-computed data in a data structure before executing the main logic of an algorithm.
- Although pre-processing takes time, it saves time during the main part of the algorithm.
-  Building a prefix sum is an example of pre-processing.

---

## Problems

**Example 1:Range Sum Subquery** 

Given an integer array `nums`, an array `queries` where `queries[i] = [x, y]` and an integer `limit`, return a boolean array that represents the answer to each query. A query is `true` if the sum of the subarray from `x` to `y` is less than `limit`, or `false` otherwise.

For example, given `nums = [1, 6, 3, 2, 7, 2]`, `queries = [[0, 3], [2, 5], [2, 4]]`, and `limit = 13`, the answer is `[true, false, true]`. For each query, the subarray sums are `[12, 14, 12]`.

```python
def answer_queries(nums, queries, limit):
```

**Solution**:

```python
def answer_queries(nums, queries, limit):
    prefix = [nums[0]]
    for i in range(1, len(nums)):
        prefix.append(nums[i] + prefix[i-1])
    
    ans = []
    for x, y in queries:
        curr = prefix[y] - prefix[x] + nums[x]
        ans.append(curr < limit)

    return ans
```

### **Algorithm**:

1. Build a prefix sum array where each element stores the cumulative sum up to that index.
2. Iterate through each query `[x, y]`.
3. Calculate the subarray sum using:`curr = prefix[y] - prefix[x] + nums[x]`
4. Compare `curr` with `limit`.
5. Append the boolean result (`True` or `False`) to `ans`.
6. Return `ans`.

### Complexity

- **Time:** O(n + q), where `n` is the length of `nums` and `q` is the number of queries.
- **Space:** O(n + q), including the prefix array and answer array.

---

**Example 2**: [2270.Number of ways to split Array](https://leetcode.com/problems/number-of-ways-to-split-array/description/)

You are given a **0-indexed** integer array `nums` of length `n`.

`nums` contains a **valid split** at index `i` if the following are true:

- The sum of the first `i + 1` elements is **greater than or equal to** the sum of the last `n - i - 1` elements.
- There is **at least one** element to the right of `i`. That is, `0 <= i < n - 1`.

Return *the number of **valid splits** in* `nums`.

**Solution**:

```python
class Solution:
    def waysToSplitArray(self, nums: List[int]) -> int:
        n = len(nums)
        
        prefix = [nums[0]]
        for i in range(1, n):
            prefix.append(nums[i] + prefix[i - 1])

        ans = 0
        for i in range(n - 1):
            left_section = prefix[i]
            right_section = prefix[-1] - prefix[i]
            if left_section >= right_section:
                ans += 1

        return ans
```

###### Algorithm

1. Build a prefix sum array.
2. Iterate through the array from index `0` to `n - 2` to ensure at least one element remains on the right.
3. Calculate the left section sum using `prefix[i]`.
4. Calculate the right section sum using `prefix[-1] - prefix[i]`.
5. If `left_section >= right_section`, increment `ans`.
6. Return `ans`.

###### Key Observation

- `prefix[i]` stores the sum of elements from index `0` to `i`.
- `prefix[-1]` stores the total sum of the array.
- Subtracting the left section sum from the total gives the right section sum.

###### Complexity

- **Time:** O(n)
- **Space:** O(n)

**Example 3**: [1480. Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/description/)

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

###### **Algorithm**:

1. Initialise `prefix` with the first element of `nums`.
2. Iterate through `nums` starting from index `1`.
3. Add the current element to the last element of `prefix`.
4. Append the resulting cumulative sum to `prefix`.
5. Return `prefix`.

###### **Complexity**:

- **Time:** O(n)
- **Space:** O(n)

**Example 4**: [1413. Minimum Value to Get Positive Step by Step Sum](https://leetcode.com/problems/minimum-value-to-get-positive-step-by-step-sum/description/)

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

###### Algorithm

1. Initialise `minVal = 0` and `total = 0`.
2. Iterate through the array and calculate the running sum.
3. Track the minimum prefix sum using `minVal`.
4. Return `1 - minVal` to obtain the minimum positive starting value that keeps every running sum at least `1`.

###### Key Observation

- Track the **minimum prefix sum** because the starting value must be large enough to prevent any running sum from dropping below `1`.
- `1 - minVal` gives the smallest valid starting value.

###### Complexity

- **Time:** O(n)
- **Space:** O(1)

**Example 5**: [2090. K Radius Subarray Averages](https://leetcode.com/problems/k-radius-subarray-averages/description/)

You are given a **0-indexed** array `nums` of `n` integers, and an integer `k`.

The **k-radius average** for a subarray of `nums` **centered** at some index `i` with the **radius** `k` is the average of **all** elements in `nums` between the indices `i - k` and `i + k` (**inclusive**). If there are less than `k` elements before **or** after the index `i`, then the **k-radius average** is `-1`.

Build and return *an array* `avgs` *of length* `n` *where* `avgs[i]` *is the **k-radius average** for the subarray centered at index* `i`.

The **average** of `x` elements is the sum of the `x` elements divided by `x`, using **integer division**. The integer division truncates toward zero, which means losing its fractional part.

- For example, the average of four elements `2`, `3`, `1`, and `5` is `(2 + 3 + 1 + 5) / 4 = 11 / 4 = 2.75`, which truncates to `2`.

**Solution**:

###### Algorithm ➡️

1. Initialise `n` with the length of `nums`.
2. Build a prefix sum array:
   - Initialise `prefix` with the first element of `nums`.
   - Iterate from index `1` to `n - 1`.
   - Add the current element to the previous prefix sum and append the result.
3. Create an `averages` array of length `n`, initialised with `-1`.
4. Calculate the window size: `2 * k + 1`.
5. If the window size is greater than `n`, return `averages`.
6. Iterate through valid centre indices from `k` to `n - k - 1`:
   - Calculate `left_bound = i - k`.
   - Calculate `right_bound = i + k`.
   - Calculate the subarray sum using the prefix sum array:
     `prefix[right_bound] - prefix[left_bound] + nums[left_bound]`.
   - Calculate the average using integer division.
   - Store the average at index `i`.
7. Return `averages`.

###### Implementation ➡️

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

###### Complexity ➡️

- **Time:** O(n)
- **Space:** O(n) 
