# Chap 7 | Misc (Anki Notes)

tag ➡️ 07-misc

**Q1**: How can we swap 2 variables in Python without using a temporary variable ? 

**Solution**:

Syntax ➡️

```python
a,b =b,a
```

Examples : 

```python
nums = [10,20]

nums[0],nums[1] = nums[1],nums[0]

# nums = [20,10]
```



**Q2**: How can we calculate the absolute value of a variable in Python ?

**Solution**:

- `abs(number)`  returns the absolute value of a number 

- Example ➡️

  ```python
  abs(-5) # 5
  ```

**Q3**: How can we declare an empty list in Python ? 

**Solution**:

```python
my_list = []
```

**Q4**: `.join()` syntax and Time and space complexity 

**Solution**:

Syntax ➡️

```python
separator.join(iterable)
```

Example ➡️

```python
words = ["Hello", "World"]

" ".join(words)
# "Hello World"

", ".join(words)
# "Hello, World"

"".join(["P", "y", "t", "h", "o", "n"])
# "Python"
```

Complexity ➡️

- Let `n` be the total number of characters in the resulting string and `m` be the number of elements.
  - **Time:** O(n + m) — Processes all elements and constructs the resulting string.
  - **Space:** O(n) — Creates a new string containing all elements.

**Q5**:How can we build a string in O(n) in Python and state its Time and Space Complexity  

**Solution**:

```python
def build_string(s):
    result = []

    for char in s:
        result.append(char)

    return "".join(result)
```

###### Complexity 

- Time :O(n)
- Space :O(n)

**Q6**: subarry , substring , subsequence and subset 

**Solution**:

| Concept     | Contiguous | Order Matters |
| ----------- | ---------- | ------------- |
| Subarray    | Yes        | Yes           |
| Substring   | Yes        | Yes           |
| Subsequence | no         | Yes           |
| Subset      | No         | no            |

**Q7**: What does `my_list[-1]` do ? 

**Solution**:

- returns the last element of the list 

  ```python
  my_list = [1,2,3,4]
  my_list[-1] # 4
  ```

