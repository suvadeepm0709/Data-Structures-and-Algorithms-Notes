# Palindrome String

Question can be found [here](https://www.geeksforgeeks.org/problems/palindrome-string0817/1)

Given a string **s**, find if it is a palindrome. A string is considered a palindrome if it reads the same forwards and backwards.

**Example :**

```
Input: s = "abba"
Output: true
Explanation: "abba" reads the same forwards and backwards, so it is a palindrome.
```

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

###### Time and Space Complexity ➡️



- **Time** : O(n)
- **Space** :O(1)