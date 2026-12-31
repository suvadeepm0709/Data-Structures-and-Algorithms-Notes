# Prefix Sum (Anki Notes)

**Q1**: Build a Prefix sum  and then state the time and space complexity

**Solution**:

Building a Prefix Sum ➡️

```python
prefix = [nums[0]]

for i in range(1, len(nums)):
    prefix.append(nums[i] + prefix[len(prefix) - 1])
```

**Complexity**:

- Time :O(n)
- Space : O(n)

---

**Q2**: What are the 2 formulas to calculate the sum of a subarray i to j (inclusive)

**Solution**:

**Formula:**

```math
\text{sum}(i,j) = prefix[j] - prefix[i-1]
```



Alternatively, to avoid the out-of-bounds case when `i = 0`:



```math
\text{sum}(i,j) = prefix[j] - prefix[i] + nums[i]

```

## 

---

**Q3**: **Range Sum Subquery** 

Given an integer array `nums`, an array `queries` where `queries[i] = [x, y]` and an integer `limit`, return a boolean array that represents the answer to each query. A query is `true` if the sum of the subarray from `x` to `y` is less than `limit`, or `false` otherwise.

For example, given `nums = [1, 6, 3, 2, 7, 2]`, `queries = [[0, 3], [2, 5], [2, 4]]`, and `limit = 13`, the answer is `[true, false, true]`. For each query, the subarray sums are `[12, 14, 12]`.

```python
def answer_queries(nums, queries, limit):
```

**Solution**:

###### Algorithm ➡️

1. Build a prefix sum array where each element stores the cumulative sum up to that index.
2. Iterate through each query `[x, y]`.
3. Calculate the subarray sum using:`curr = prefix[y] - prefix[x] + nums[x]`
4. Compare `curr` with `limit`.
5. Append the boolean result (`True` or `False`) to `ans`.
6. Return `ans`.

###### Implementation ➡️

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

###### Complexity ➡️

- **Time:** O(n + q), where `n` is the length of `nums` and `q` is the number of queries.
- **Space:** O(n + q), including the prefix array and answer array.

---

**Q4**:  [2270.Number of ways to split Array](https://leetcode.com/problems/number-of-ways-to-split-array/description/)

You are given a **0-indexed** integer array `nums` of length `n`.

`nums` contains a **valid split** at index `i` if the following are true:

- The sum of the first `i + 1` elements is **greater than or equal to** the sum of the last `n - i - 1` elements.
- There is **at least one** element to the right of `i`. That is, `0 <= i < n - 1`.

Return *the number of **valid splits** in* `nums`.

**Solution**:

###### Algorithm ➡️

1. Build a prefix sum array.
2. Iterate through the array from index `0` to `n - 2` to ensure at least one element remains on the right.
3. Calculate the left section sum using `prefix[i]`.
4. Calculate the right section sum using `prefix[-1] - prefix[i]`.
5. If `left_section >= right_section`, increment `ans`.
6. Return `ans`.

###### Implementation ➡️

```python
class Solution:
    def waysToSplitArray(self, nums: List[int]) -> int:
        n = len(nums)
        
        prefix = [nums[0]]
        for i in range(1, n):
            prefix.append(nums[i] + prefix[i-1])

        ans = 0
        for i in range(n - 1):
            left_section = prefix[i]
            right_section = prefix[-1] - prefix[i]
            if left_section >= right_section:
                ans += 1

        return ans
```

###### Complexity

- **Time:** O(n)
- **Space:** O(n)