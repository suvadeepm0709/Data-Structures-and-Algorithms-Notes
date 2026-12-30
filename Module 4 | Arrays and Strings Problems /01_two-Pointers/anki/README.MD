## Two Pointers (Anki Notes)

**Q1**:: [Palindrome String](https://www.geeksforgeeks.org/problems/palindrome-string0817/1)

Given a string **s**, find if it is a palindrome. A string is considered a palindrome if it reads the same forwards and backwards.

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers:
   - `left = 0`
   - `right = len(s) - 1`
2. While `left < right`:
   - If `s[left] != s[right]`, return `False`.
   - Increment `left` and decrement `right`.
3. If all character pairs match, return `True`.

###### Implementation ➡️

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # code here
        left = 0
        right = len(s) - 1
        while left < right :
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True
```

###### Time and Space Complexity ➡️

- **Time** : \[O(n)\]
- **Space** :\[O(1)\]

---

**Q2**: [Two Sum (Sorted Array)](https://www.hellointerview.com/learn/code/two-pointers/two-sum)

Given a **sorted array** of integers nums, determine if there exists a pair of numbers that sum to a given target.

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers:
   - `left = 0`
   - `right = len(nums) - 1`
2. While `left < right`:
   - Calculate `curr = nums[left] + nums[right]`.
   - If `curr == target`, return `True`.
   - If `curr > target`, decrement `right`.
   - If `curr < target`, increment `left`.
3. If no pair is found, return `False`.

###### Implementation ➡️

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> bool:
        left = 0
        right = len(nums) - 1
        while left < right:
            curr = nums[left] + nums[right]

            if curr == target:
                return True
            elif curr > target:
                right -= 1
            elif curr < target:
                left += 1
        return False
```

###### Complexity ➡️

- **Time**  : \[O(n)\]

- **Space** : \[O(1)\]

---

**Q3**: [344.Reverse String](https://leetcode.com/problems/reverse-string/description/)

Write a function that reverses a string. The input string is given as an array of characters `s`.You must do this by modifying the input array [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) with `O(1)` extra memory.

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers:
   - `left = 0`
   - `right = len(s) - 1`
2. While `left < right`:
   - Swap `s[left]` and `s[right]`.
   - Increment `left`.
   - Decrement `right`.
3. The string is reversed in-place.

###### Implementation ➡️

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """
        left = 0
        right = len(s) - 1
        while left < right : 
            s[left],s[right] = s[right],s[left]
            left +=1
            right -=1
```

###### Complexity ➡️

- Time : \[O(n)\]

- Space :\[O(1)\]

