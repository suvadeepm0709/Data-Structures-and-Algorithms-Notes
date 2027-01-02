# Chap 3 | Counting

**Q1**: Longest substring with at most k unique characters

You are given a string `s` and an integer `k`. Find the length of the longest substring that contains **at most** `k` distinct characters.

For example, given `s = "eceba"` and `k = 2`, return `3`. The longest substring with at most `2` distinct characters is `"ece"`.

**Solution**:

###### Algorithm **➡️**

1. Initialise a `defaultdict(int)` named `counts` to track the frequency of characters in the current window.
2. Initialise `left = 0` and `ans = 0`.
3. Expand the window by iterating through the string using `right`.
4. Increment the frequency of `s[right]` in `counts`.
5. While the number of distinct characters exceeds `k`:
   - Decrement the frequency of `s[left]`.
   - If its frequency becomes `0`, remove it from `counts`.
   - Move `left` forward.
6. Update `ans` with the maximum valid window length: `right - left + 1`.
7. Return `ans`.

###### Implementation 

```python
from collections import defaultdict

def find_longest_substring(s, k):
    counts = defaultdict(int)
    left = ans = 0
    for right in range(len(s)):
        counts[s[right]] += 1
        while len(counts) > k:
            counts[s[left]] -= 1
            if counts[s[left]] == 0:
                del counts[s[left]]
            left += 1
        
        ans = max(ans, right - left + 1)
    
    return ans
```

###### Complexity 

- **Time:** \(O(n)\) — Each character is added and removed from the window at most once. Dictionary operations take average \(O(1)\).
- **Space:** \(O(\min(n, |\Sigma|))\) — Stores frequencies of distinct characters in the current window, where \(\Sigma\) is the character set.

Note ➡️

In Python, the [collections module](https://docs.python.org/3/library/collections.html) provides very useful data structures. We will be using a [defaultdict](https://docs.python.org/3/library/collections.html#collections.defaultdict) in the Python code. Functionality-wise, a defaultdict is the same as a hash map, it's just more pleasant to work with.

**Q2**: [2248.Intersection of Multiple Arrays](https://leetcode.com/problems/intersection-of-multiple-arrays/description/)

Given a 2D integer array `nums` where `nums[i]` is a non-empty array of **distinct** positive integers, return *the list of integers that are present in **each array** of* `nums` *sorted in **ascending order***.

 **Example 1:**

Input: nums = `[[3,1,2,4,5],[1,2,3,4],[3,4,5,6]]`
Output: `[3,4]`
Explanation: 
The only integers present in each of `nums[0] = [3,1,2,4,5]`, `nums[1] = [1,2,3,4]`, and `nums[2] = [3,4,5,6]` are `3` and `4`, so we return `[3,4]`.

**Solution**:

###### Algorithm **➡️**

1. Initialise a `defaultdict(int)` named `counts` to track the frequency of each number across all arrays.
2. Iterate through every array and increment the frequency of each number.
3. Initialise an empty list `ans` and calculate `n = len(nums)`.
4. Iterate through the keys in `counts`:
   - If `counts[key] == n`, the number appears in every array. Append it to `ans`.
5. Sort `ans` in ascending order.
6. Return `ans`.

###### Implementation 

```python
from collections import defaultdict

class Solution:
    def intersection(self, nums: List[List[int]]) -> List[int]:
        counts = defaultdict(int)
        for arr in nums:
            for x in arr:
                counts[x] += 1

        n = len(nums)
        ans = []
        for key in counts:
            if counts[key] == n:
                ans.append(key)
        
        ans.sort()
        return ans
```

###### Complexity **➡️**

Let:

- `m` = total number of elements across all arrays.
- `u` = number of distinct elements across all arrays.
- **Time:** O(m + u\log u) — Counting takes O(m); collecting common elements takes O(u); sorting takes O(u\log u).
- **Space:** O(u) — The frequency dictionary stores at most `u` distinct elements, and the answer list stores at most `u` elements.

**Q3**: [1941, Check if all Characters Have Equal Number of Occurrences](https://leetcode.com/problems/check-if-all-characters-have-equal-number-of-occurrences/description/)

Given a string `s`, return `true` *if* `s` *is a **good** string, or* `false` *otherwise*.

A string `s` is **good** if **all** the characters that appear in `s` have the **same** number of occurrences (i.e., the same frequency).

**Example 1:**

```bash
Input: s = "abacbc"
Output: true
Explanation: The characters that appear in s are 'a', 'b', and 'c'. All characters occur 2 times in s.
```

**Solution**:

###### Algorithm ➡️

1. Initialise a `defaultdict(int)` named `counts` to track the frequency of each character.
2. Iterate through `s` and increment the frequency of each character.
3. Extract all character frequencies using `counts.values()`.
4. Convert the frequencies into a set to remove duplicates.
5. If the set contains exactly one unique frequency, return `True`; otherwise, return `False`.

###### Implementation ➡️

```python
from collections import defaultdict

class Solution:
    def areOccurrencesEqual(self, s: str) -> bool:
        counts = defaultdict(int)
        for c in s:
            counts[c] += 1
        
        frequencies = counts.values()
        return len(set(frequencies)) == 1
```

###### Complexity 

Let:

- `n` = length of the string.
- `u` = number of distinct characters.
- **Time:** \(O(n)\) — Counting characters takes \(O(n)\); converting the frequencies into a set takes \(O(u)\).
- **Space:** \(O(u)\) — The dictionary and frequency set store at most `u` distinct frequencies/characters.

**Q4**: [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/description/)

Given an array of integers `nums` and an integer `k`, return *the total number of subarrays whose sum equals to* `k`.

A subarray is a contiguous **non-empty** sequence of elements within an array.

**Example 1:**

```
Input: nums = [1,1,1], k = 2
Output: 2
```

**Solution**:

###### Algorithm ➡️

1. Initialize a frequency dictionary `counts` using `defaultdict(int)`.
2. Set `counts[0] = 1` to account for subarrays starting at index `0`.
3. Initialize `curr = 0` (running prefix sum) and `ans = 0`.
4. Iterate through each number in `nums`:
   - Add the current number to `curr`.
   - Calculate the required previous prefix sum: `curr - k`.
   - Add `counts[curr - k]` to `ans` because each occurrence represents a subarray ending at the current index with sum `k`.
   - Increment `counts[curr]` to record the current prefix sum.
5. Return `ans`.

###### Implementation

```python
from collections import defaultdict

class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        counts = defaultdict(int)
        counts[0] = 1 
        ans = curr = 0 
        for num in nums:
            curr += num
            ans += counts[curr-k]
            counts[curr] += 1
        return ans
```

###### **Complexity ➡️**

- **Time:** \(O(n)\) — One traversal of `nums`; dictionary operations take \(O(1)\) average time.
- **Space:** \(O(n)\) — The dictionary can store up to \(n+1\) distinct prefix sums.

**Q5**: [Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/description/)

Given an array of integers `nums` and an integer `k`. A continuous subarray is called **nice** if there are `k` odd numbers on it.

Return *the number of **nice** sub-arrays*.

**Example 1:**

```
Input: nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: The only sub-arrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].
```
