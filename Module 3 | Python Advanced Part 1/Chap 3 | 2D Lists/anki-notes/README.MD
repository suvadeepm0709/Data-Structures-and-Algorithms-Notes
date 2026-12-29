# 2D Lists

Anki ➡️03-2d-lists

**Q1**:How can we iterate over a 2D List 

**Solution**:

```python
nested_list = [[1], [2, 3], [4, 5, 6]]

for sublist in nested_list:
    for element in sublist:
        print(element)
```

**Q2**: Create a 2* 3 grid of zeroes with Python 

**Solution**:

Method 1 ➡️

```python
grid = [[0 for i in range(3)] for j in range(2)]

print(grid)

# [[0,0,0],[0,0,0]]
```

Method 2 ➡️

```python
grid = [[0] * 3 for _ in range(2)]
```

We create a list of zeroes with `[0] * 3` and use it for outer list with list comprehension .Since the variable in the for loop is not used , we use an underscore `_` to indicate that it is a throwaway variable .This is a common convention in Python  