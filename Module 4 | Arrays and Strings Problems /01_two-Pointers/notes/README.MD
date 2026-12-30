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

###### Complexity ➡️

- **Time** : \[O(n)\]

- **Space** :\[O(1)\]

**Q2** [Two Sum(Sorted Array)](https://www.hellointerview.com/learn/code/two-pointers/two-sum)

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

###### Complexity

- Time  : \[O(n)\]

- Space : \[O(1)\]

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

**Q4**: [977.Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/description/)

Given an integer array `nums` sorted in **non-decreasing** order, return *an array of **the squares of each number** sorted in non-decreasing order*.

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers:
   - `left = 0`
   - `right = len(nums) - 1`
2. Create a result array of size `n`, initialised with zeros.
3. Iterate through the result array from right to left:
   - Compare `abs(nums[left])` and `abs(nums[right])`.
   - If the left element has a smaller absolute value, square the right element, place it at the current position, and decrement `right`.
   - Otherwise, square the left element, place it at the current position, and increment `left`.
4. Return the result array.

###### Implementation ➡️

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

###### Key Points ➡️

- We fill the result array **from right to left** because the largest absolute value produces the largest square

###### Complexity ➡️

- Time :\[O(n)\]

- Space :\[O(n)\]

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

### Two Pointers General Note

- Two pointers just refers to using two integer variables to move along some iterables. The strategies we looked at in this article are the most common patterns, but always be on the lookout for a different way to approach a problem. There are even problems that make use of "three pointers".
