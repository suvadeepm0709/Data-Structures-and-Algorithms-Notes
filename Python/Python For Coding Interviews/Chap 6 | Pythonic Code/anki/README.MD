# Pythonic Code

Tag ➡️ 06-pythonic-code

**Q1**: What is unpacking in Python and what happens if the number of variables does not match the elements ? 

**Solution**:

```python
point1 = [0,0]
point2 = [2,4]
x1,y1 = point1 #x1=0, y1=0
x2,y2 = point2 #x2=2, y2=4
```

if we attempt with not enough variables on the left-side, we will get a `ValueError`.

```python
x, y = [0, 0, 0] # ValueError: too many values to unpack (expected 2)
```

Unpacking also works with tuples and sets with the same syntax

**Q2**: What is loop unpacking in Python?

**Solution**:

Directly assigns each inner iterable's elements to loop variables.

```python
points = [[0, 0], [2, 4], [3, 6], [5, 10]]

for x, y in points:
    print(f"x: {x}, y: {y}")
```

**Q3**: What is the enumerate function and what is its Time Complexity ?

**Solution**:

Suppose we wanted to loop over an array and we needed to access both the index and the element at that index

The Pythonic way to do this is to use the `enumerate()` function:

```python
nums = [2, 7, 9, 2]

for i, n in enumerate(nums):
    print(i, n)
```

The `enumerate()` function returns a tuple of the index and the element at that index. We can unpack this tuple into two variables in the for loop.

Time Complexity of iteration with enumerate ➡️ O(n)

**Q4**: What is the  zip() function and what is its Time Complexity 

**Solution**:

Python provides an easy way to iterate over multiple lists at the same time using the `zip()` function. The `zip()` function takes multiple lists as arguments and returns an iterator of tuples. Each tuple contains an element from each list.

```python
names = ['Alice', 'Bob', 'Charlie', 'David']
scores = [90, 85, 88, 92]

for name, score in zip(names, scores):
    print(f"{name} scored {score}")
```

Time and Space Complexity

- Time complexity: O(1)

  - The `zip()` function returns an iterator at the beginning of the input lists, so it doesn't traverse the entire lists.

  Space complexity: O(1)

  - The `zip()` function returns an iterator so it doesn't actually create a new list of tuples in memory.

**Q5**: How can we write multiple comparisons more concisely in Python?

**Solution**:

Python supports chained comparisons.

```bash
Example:
0 < x < 10

Equivalent to:
0 < x and x < 10
```

**Q6**: How can max() and min() enforce minimum and maximum values?

**Solution**:

```python
x = max(0, x)    # Enforces minimum: x >= 0
x = min(100, x)  # Enforces maximum: x <= 100
```