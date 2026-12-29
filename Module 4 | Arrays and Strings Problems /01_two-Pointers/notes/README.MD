# Two Pointers

## Core Idea ➡️

- Two pointers is an algorithm which involves having two integer variables that both move along an iterable
- There are several ways to implement two pointers

### Two Pointers Variant 1 ➡️

- Start the pointers at the edges of the input. Move them towards each other until they meet.

- Algorithm ➡️

  ```python
  def fn(arr):
      left = 0
      right = len(arr) - 1
  
      while left < right:
          # Do some logic here depending on the problem
  
          # Do some more logic to decide:
          # 1. left += 1
          # 2. right -= 1
          # 3. Both left += 1 and right -= 1
  
          if condition1:
              left += 1
          elif condition2:
              right -= 1
          else:
              left += 1
              right -= 1
  ```

- Time Complexity of this algorithm 
  - We will never have more than O(n) iterations for the while loop because the pointers start n away from each other and move at least one step closer in every iteration.
  - Therefore, if we can keep the work inside each iteration at O(1), this technique will result in a linear runtime

### Problems on Variant 1 

**Q1**: [Palindrome String](https://www.geeksforgeeks.org/problems/palindrome-string0817/1)

Given a string **s**, find if it is a palindrome. A string is considered a palindrome if it reads the same forwards and backwards.

**Solution**:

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

Time : O(n)

Space :O(1)

**Q2** [Two Sum(Sorted Array)](https://www.hellointerview.com/learn/code/two-pointers/two-sum)

**Solution**:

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

Time  : O(n)

Space : O(1)

**Q3**: [344.Reverse String](https://leetcode.com/problems/reverse-string/description/)

Write a function that reverses a string. The input string is given as an array of characters `s`.You must do this by modifying the input array [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) with `O(1)` extra memory.

**Solution**:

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

Time : O(n)

Space :O(1)

**Q4**: [977.Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/description/)

Given an integer array `nums` sorted in **non-decreasing** order, return *an array of **the squares of each number** sorted in non-decreasing order*.

**Solution**:

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        n = len(nums)
        left = 0
        right = n - 1
        my_list = [0] * n
        
        for i in range(n-1,-1,-1):
            if abs(nums[left]) < abs(nums[right]):
                my_list[i] = nums[right] ** 2
                right -= 1
            else :
                my_list[i] = nums[left] ** 2
                left += 1
        return my_list
```

Time :O(n)

Space :O(n)

**Q5**: [917. Reverse Only Letters](https://leetcode.com/problems/reverse-only-letters/description/)

Given a string `s`, reverse the string according to the following rules:

- All the characters that are not English letters remain in the same position.
- All the English letters (lowercase or uppercase) should be reversed.

Return `s` *after reversing it*.

**Solution**:

```python
class Solution:
    def reverseOnlyLetters(self, s: str) -> str:
        chars = list(s)
        n = len(s)
        left = 0
        right = n-1
        while left<right:
            if not chars[left].isalpha():
                left += 1
            elif not chars[right].isalpha():
                right -= 1
            else:
                chars[left],chars[right] = chars[right],chars[left]
                left += 1
                right -= 1
        return "".join(chars)
```

- Time : 
- Space : 

**Q6**: [2000. Reverse Prefix of Word](https://leetcode.com/problems/reverse-prefix-of-word/description/)

Given a **0-indexed** string `word` and a character `ch`, **reverse** the segment of `word` that starts at index `0` and ends at the index of the **first occurrence** of `ch` (**inclusive**). If the character `ch` does not exist in `word`, do nothing.

- For example, if `word = "abcdefd"` and `ch = "d"`, then you should **reverse** the segment that starts at `0` and ends at `3` (**inclusive**). The resulting string will be `"dcbaefd"`.

Return *the resulting string*.

**Solution**:

```python
class Solution:
    def reversePrefix(self, word: str, ch: str) -> str:
        i = -1

        for j in range(len(word)):
            if word[j] == ch:
                i = j
                break

        if i == -1:
            return word

        l = 0
        r = i
        arr = list(word)

        while l < r:
            arr[l], arr[r] = arr[r], arr[l]
            l += 1
            r -= 1

        return "".join(arr)
        
```

Time : 

Space : 

### Two Pointers Variant 2 ➡️

- Move along both inputs simultaneously until all elements have been checked.

- Algorithm ➡️

  ```python
  def fn(arr1, arr2):
      i = 0
      j = 0
  
      while i < len(arr1) and j < len(arr2):
          # Do some logic here
  
          # Decide:
          # i += 1
          # j += 1
          # or both
  
      while i < len(arr1):
          # Do some logic here
          i += 1
  
      while j < len(arr2):
          # Do some logic here
          j += 1
  ```

  - Time  Complexity :

    - This method will have a linear time complexity of O(n+m) if the work inside the while loop is O(1), where `n = arr1.length` and `m = arr2.length`
    - This is because at every iteration, we move at least one pointer forward, and the pointers cannot be moved forward more than `n + m` times without the arrays being exhausted


### Problems on Variant 2 ➡️

**Q1**:[Merge Two Sorted Arrays](https://www.naukri.com/code360/problems/ninja-and-sorted-arrays_1214628)

Ninja has been given two sorted integer arrays/lists ‘ARR1’ and ‘ARR2’ of size ‘M’ and ‘N’. Ninja has to merge these sorted arrays/lists into ‘ARR1’ as one sorted array. You may have to assume that ‘ARR1’ has a size equal to ‘M’ + ‘N’ such that ‘ARR1’ has enough space to add all the elements of ‘ARR2’ in ‘ARR1’.

**Solution**:

```python
def ninjaAndSortedArrays(arr1,arr2,m,n):
    i = 0
    j = 0 

    result = []

    while i<m and j<n:
        if arr1[i]<arr2[j]:
            result.append(arr1[i])
            i+= 1
        else:
            result.append(arr2[j])
            j+=1
    while i<m:
        result.append(arr1[i])
        i+=1
    while j<n:
        result.append(arr2[j])
        j+=1
    for i in range(m+n):
        arr1[i]= result[i]
    return arr1

```



Time :O(n+m)
Space :O(1)

**Q2**: [392.Is Subsequence](https://leetcode.com/problems/is-subsequence/description/)

Given two strings `s` and `t`, return `true` *if* `s` *is a **subsequence** of* `t`*, or* `false` *otherwise*.

A **subsequence** of a string is a new string that is formed from the original string by deleting some (can be none) of the characters without disturbing the relative positions of the remaining characters. (i.e., `"ace"` is a subsequence of `"abcde"` while `"aec"` is not).

**Solution**:

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0
        j = 0

        while i < len(s) and j < len(t):
            if s[i] == t[j]:
                i += 1
            j += 1

        return i == len(s)
```



Time and Space Complexity :

- **Time:** O(n)
- **Space:** O(1)

**Q3**:[2540.Minimum Common Value](https://leetcode.com/problems/minimum-common-value/description/)

Given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, return *the **minimum integer common** to both arrays*. If there is no common integer amongst `nums1` and `nums2`, return `-1`.

Note that an integer is said to be **common** to `nums1` and `nums2` if both arrays have **at least one** occurrence of that integer.

**Solution**:

```python
def getCommon(nums1, nums2):
    i = 0
    j = 0

    while i < len(nums1) and j < len(nums2):
        if nums1[i] < nums2[j]:
            i += 1
        elif nums1[i] > nums2[j]:
            j += 1
        else:
            return nums1[i]

    return -1
```

Time :O(n)

Space :O(1)

### Two Pointers General Note

- Two pointers just refers to using two integer variables to move along some iterables. The strategies we looked at in this article are the most common patterns, but always be on the lookout for a different way to approach a problem. There are even problems that make use of "three pointers".

**Q1**: [Move zeroes](https://leetcode.com/problems/move-zeroes/description/)

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Note** that you must do this in-place without making a copy of the array.

**Solution**:

```python
def moveZeroes(nums):
    l = 0

    for r in range(len(nums)):
        if nums[r] != 0:
            nums[l], nums[r] = nums[r], nums[l]
            l += 1

```

Time :O(n)

Space :O(1)

