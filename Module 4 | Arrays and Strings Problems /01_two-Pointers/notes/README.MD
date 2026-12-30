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

**Q1**:Merge Two Sorted Arrays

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

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers, `i = 0` and `j = 0`, to track the elements of `arr1` and `arr2`.
2. Create an empty result array `ans`.
3. While both pointers are within their respective arrays:
   - Compare `arr1[i]` and `arr2[j]`.
   - Append the smaller element to `ans`.
   - Move the pointer of the array from which the element was taken forward.
4. Append the remaining elements of `arr1`, if any.
5. Append the remaining elements of `arr2`, if any.
6. Return `ans`.

###### Implementation ➡️

```python
def combine(arr1, arr2):
    # ans is the answer
    ans = []
    i = j = 0
    while i < len(arr1) and j < len(arr2):
        if arr1[i] < arr2[j]:
            ans.append(arr1[i])
            i += 1
        else:
            ans.append(arr2[j])
            j += 1
    
    while i < len(arr1):
        ans.append(arr1[i])
        i += 1
    
    while j < len(arr2):
        ans.append(arr2[j])
        j += 1
    
    return ans

```

###### Complexity ➡️

- Time :\[O(n+m)\]
- Space :\[O(1)\]



**Q2**: [392.Is Subsequence](https://leetcode.com/problems/is-subsequence/description/)

Given two strings `s` and `t`, return `true` *if* `s` *is a **subsequence** of* `t`*, or* `false` *otherwise*.

A **subsequence** of a string is a new string that is formed from the original string by deleting some (can be none) of the characters without disturbing the relative positions of the remaining characters. (i.e., `"ace"` is a subsequence of `"abcde"` while `"aec"` is not).

**Solution**:

###### Algorithm ➡️

1. Initialise two pointers:
   - `i = 0` to track string `s`.
   - `j = 0` to track string `t`.
2. While both pointers are within their respective strings:
   - If `s[i] == t[j]`, increment `i` to move to the next character in `s`.
   - Increment `j` to move through `t`.
3. If `i == len(s)`, all characters of `s` were found in the correct order in `t`. Return `True`.
4. Otherwise, return `False`.

###### Implementation ➡️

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

###### Complexity ➡️

- **Time:** \[O(n)\] , where `n` is the length of `t`.
- **Space:** \[O(1)\]

### Two Pointers General Note

- Two pointers just refers to using two integer variables to move along some iterables. The strategies we looked at in this article are the most common patterns, but always be on the lookout for a different way to approach a problem. There are even problems that make use of "three pointers".
