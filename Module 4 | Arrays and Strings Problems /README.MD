# Arrays and String Problems

## Two Pointers

| Questions                     | Link                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| Palindrome String             | [Question Link](https://www.geeksforgeeks.org/problems/palindrome-string0817/1) |
| Two Sum (Sorted Array)        | [Question Link](https://www.hellointerview.com/learn/code/two-pointers/two-sum) |
| 344.Reverse String            | [Question Link](https://leetcode.com/problems/reverse-string/description/) |
| 977.Squares of a Sorted Array | [Question Link](https://leetcode.com/problems/squares-of-a-sorted-array/description/) |
| Merge Two Sorted Arrays       | Solve it on Python Compiler                                  |
| 392.Is Subsequence            | [Question Link](https://leetcode.com/problems/is-subsequence/description/) |

**Merge Two Sorted Arrays**

Given two sorted integer arrays `arr1` and `arr2` , return a new array that combines both of them and is also sorted

Example :

```
arr1 = [1,4,7,20]
arr2 = [3,5,6]
final_output = [1,3,4,5,6,7,20]
```

Function Defination :

```python
def combine(arr1,arr2):
```

---

## Sliding Window

Q1 ➡️ Longest Subarray with Sum at Most K 

Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`. 

Example:

`k = 8` , `nums = [3,1,2,7,4,2,1,1,5]`, Output : `4`

Function defination : 

```python  
def find_length(nums, k):
```



**Q2**:**Longest Substring of 1s After Flipping at Most One 0**

Flip at most 1 0s: You are given a binary string `s` (a string containing only `"0"` and `"1"`). You may choose up to one `"0"` and flip it to a `"1"`. What is the length of the longest substring achievable that contains only `"1"`?

For example, given `s = "1101100111"`, the answer is `5`. If you perform the flip at index `2`, the string becomes `1111100111`.

Function Definition: 

```python
def find_length(s):
```

| Questions                         | Link                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| 1004. Max Consecutive Ones Ⅲ      | [Question Link](https://leetcode.com/problems/max-consecutive-ones-iii/description/) |
| 713. Subarray Product Less than K | [Question Link](https://leetcode.com/problems/subarray-product-less-than-k/description/) |
| Max Sum Subarry of Size K         | [Question Link](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1) |
| 643. Maximum Average Subarray Ⅰ   | [Question Link](https://leetcode.com/problems/maximum-average-subarray-i/description/) |

---

## Prefix Sum

**Range Sum Subquery**:

Given an integer array `nums`, an array `queries` where `queries[i] = [x, y]` and an integer `limit`, return a boolean array that represents the answer to each query. A query is `true` if the sum of the subarray from `x` to `y` is less than `limit`, or `false` otherwise.

For example, given `nums = [1, 6, 3, 2, 7, 2]`, `queries = [[0, 3], [2, 5], [2, 4]]`, and `limit = 13`, the answer is `[true, false, true]`. For each query, the subarray sums are `[12, 14, 12]`.

```python
def answer_queries(nums, queries, limit):
```



| Questions                                            | Link                                                         |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| 2270.Number of ways to split Array                   | [Question Link](https://leetcode.com/problems/number-of-ways-to-split-array/description/) |
| 1480.Running Sum of 1d Array                         | [Question Link](https://leetcode.com/problems/running-sum-of-1d-array/description/) |
| 1413. Minimum Value to Get Positive Step by Step Sum | [Question Link](https://leetcode.com/problems/minimum-value-to-get-positive-step-by-step-sum/description/) |
| 2090. K Radius Subarray Averages                     | [Question Link](https://leetcode.com/problems/k-radius-subarray-averages/description/) |

