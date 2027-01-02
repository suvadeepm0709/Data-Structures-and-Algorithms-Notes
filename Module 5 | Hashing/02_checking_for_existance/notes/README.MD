# Chap 2 | Checking for existance

**Q1**:[1. Two Sum](https://leetcode.com/problems/two-sum/description/)

You are given an array of integers `nums` and an integer `target`, return *indices of the two numbers such that they add up to `target`*.

You may assume that each input would have ***exactly\* one solution**, and you may not use the *same* element twice.

You can return the answer in any order.

**Example 1:**

**Input:** `nums = [2,7,11,15], target = 9`

**Output:** `[0,1]`

**Solution**:

###### Algorithm 

1. Initialise an empty dictionary `dic` to store `{number: index}`.
2. Iterate through `nums` using index `i`.
3. Calculate the complement: `target - nums[i]`.
4. Check if the complement exists in `dic`:
   - If yes, return `[i, dic[complement]]`.
   - Otherwise, store the current number and its index: `dic[nums[i]] = i`.
5. Return the indices when the complement is found.

###### Implementation 

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        dic ={}
        for i in range(len(nums)):
            num = nums[i]
            complement = target - num
            if complement in dic:
                return [i,dic[complement]]
            dic[num]=i
```

###### Complexity 

- **Time:** O(n) 
- **Space:** O(n) 

---

**Q2**: [2351.First Letter to Appear Twice](https://leetcode.com/problems/first-letter-to-appear-twice/description/)

Given a string `s` consisting of lowercase English letters, return *the first letter to appear **twice***.

**Note**:

- A letter `a` appears twice before another letter `b` if the **second** occurrence of `a` is before the **second** occurrence of `b`.
- `s` will contain at least one letter that appears twice.

**Example 1:**

Input: s = "abccbaacz"
Output: "c"
Explanation:
The letter 'a' appears on the indexes 0, 5 and 6.
The letter 'b' appears on the indexes 1 and 4.
The letter 'c' appears on the indexes 2, 3 and 7.
The letter 'z' appears on the index 8.
The letter 'c' is the first letter to appear twice, because out of all the letters the index of its second occurrence is the smallest.

**Solution**:

###### Algorithm

1. Initialise an empty set `seen` to store previously encountered characters.
2. Iterate through each character `c` in `s`.
3. Check if `c` already exists in `seen`:
   - If yes, return `c` (its second occurrence has been found).
   - Otherwise, add `c` to `seen`.
4. Return immediately when the first repeated character is found.

######  Implementation 

```python
class Solution:
    def repeatedCharacter(self, s: str) -> str:
        seen = set()
        for c in s:
            if c in seen:
                return c
            seen.add(c)
```

###### Complexity 

- **Time:** O(n) 
- **Space:** O(1)

**Q3**: `x+1` and `x-1` not in nums 

Given an integer array `nums`, find all the numbers `x` in `nums` that satisfy the following: `x + 1` is not in `nums`, and `x - 1` is not in `nums`.

If a valid number `x` appears multiple times, you only need to include it in the answer once.

**Solution**:

###### Algorithm 

1. Convert `nums` into a set `nums_set` to remove duplicates and enable average \(O(1)\) membership checks.
2. Initialise an empty list `ans` to store valid numbers.
3. Iterate through each unique number `num` in `nums_set`.
4. Check whether both `num + 1` and `num - 1` are absent from `nums_set`.
5. If both are absent, append `num` to `ans`.
6. Return `ans`.

###### Implementation 

```python
def find_numbers(nums):
    ans = []
    nums_set = set(nums)

    for num in nums_set:
        if (num + 1 not in nums_set) and (num - 1 not in nums_set):
            ans.append(num)
    
    return ans
```

###### Complexity 

- Time :O(n)
- Space :O(n)

**Q4**: [Check if sentence is panagram](https://leetcode.com/problems/check-if-the-sentence-is-pangram/description/)

A **pangram** is a sentence where every letter of the English alphabet appears at least once.

Given a string `sentence` containing only lowercase English letters, return `true` *if* `sentence` *is a **pangram**, or* `false` *otherwise.*

**Example 1:**

Input: sentence = "thequickbrownfoxjumpsoverthelazydog"
Output: true
Explanation: sentence contains at least one of every letter of the English alphabet.

**Solution**:

###### Algorithm ➡️

1. Convert `sentence` into a set to remove duplicate characters.
2. Check whether the set contains exactly `26` unique characters.
3. If its length is `26`, return `True`; otherwise, return `False`.

###### Implementation ➡️

```python
class Solution:
    def checkIfPangram(self, sentence: str) -> bool:
        my_set = set(sentence)
        return len(my_set) == 26
        
```

###### Complexity ➡️

- **Time:** O(n) 
- **Space:** O(1)

**Q5**: [Missing Number](https://leetcode.com/problems/missing-number/description/)

Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return *the only number in the range that is missing from the array.*

**Example 1:**

**Input:** nums = [3,0,1]

**Output:** 2

**Explanation:**

`n = 3` since there are 3 numbers, so all numbers are in the range `[0,3]`. 2 is the missing number in the range since it does not appear in `nums`.

**Solution**:

###### Algorithm **➡️**

1. Convert `nums` into a set `num_set` for average \(O(1)\) membership checks.
2. Calculate `n = len(nums)`. The expected range is `[0, n]`.
3. Iterate through every number in `range(n + 1)`.
4. Check if the current number exists in `num_set`:
   - If not, return that number as the missing number.

###### Implementation

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:
        num_set = set(nums)
        n = len(nums)

        for number in range(n + 1):
            if number not in num_set:
                return number
```

###### Complexity**➡️**

- **Time:** O(n)
- **Space:** O(n)

**Q6**: [Counting Elements](https://leetcode.com/problems/counting-elements/description/)

Given an integer array `arr`, count how many elements `x` there are, such that `x + 1` is also in `arr`. If there are duplicates in `arr`, count them separately.

**Example 1:**

```
Input: arr = [1,2,3]
Output: 2
Explanation: 1 and 2 are counted cause 2 and 3 are in arr.
```

**Solution**:

###### Algorithm ➡️

1. Convert `arr` into a set `num_set` for average \(O(1)\) membership checks.
2. Initialise `count = 0`.
3. Iterate through the **original array** `arr` to preserve duplicates.
4. For each `num`, check whether `num + 1` exists in `num_set`.
5. If it exists, increment `count`.
6. Return `count`.

###### Implementation ➡️

```python
class Solution:
    def countElements(self, arr: list[int]) -> int:
        num_set = set(arr)
        count = 0

        for num in arr:
            if num + 1 in num_set:
                count += 1

        return count
```

#### **Complexity ➡️**

- **Time:** O(n)
- **Space:** O(n) 

