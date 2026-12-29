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

