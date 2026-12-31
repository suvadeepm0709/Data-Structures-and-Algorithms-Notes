# Python Tips and Tricks

## Swapping Two elements in Python

- Python allows two variables or elements to be swapped using multiple assignments
- No temporary variables is required

**Syntax** : 

```python
a,b = b,a
```

**Example**:

```python
nums = [10,20]

nums[0],nums[1] = nums[1],nums[0]

# nums = [20,10]
```

## `abs()` - Absolute Value

- `abs(number)` returns the absolute value of a number

Example : 

```python
abs(-5) # 5
```

## How can we declare an empty list in Python

```python
my_list = []
```

## `.join()`

- Joins elements of an iterable into a single string using a specified separator.

### Syntax

```python
separator.join(iterable)
```

### Examples

```python
words = ["Hello", "World"]

" ".join(words)
# "Hello World"

", ".join(words)
# "Hello, World"

"".join(["P", "y", "t", "h", "o", "n"])
# "Python"
```

### Complexity

Let `n` be the total number of characters in the resulting string and `m` be the number of elements.

- **Time:** O(n + m) — Processes all elements and constructs the resulting string.
- **Space:** O(n) — Creates a new string containing all elements.

