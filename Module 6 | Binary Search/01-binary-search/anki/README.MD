# Chap 1 | Binary Search (Anki Notes)

Tag ➡️ `01-binary-search`

**Q1**: What is the Time and Space Complexity of Binary Search ? 

**Solution**:

- Complexity
  - **Time** :O(logn)
  - **Space** :O(1)

**Card 2**: Binary Search Templates

**Q1**: Write the template for binary search with no duplicates 

```python
def binary_search(arr,target):
```

**Solution**:

```python
def binary_search(arr, target):
    left = 0
    right = len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            # do something
            return
        if arr[mid] > target:
            right = mid - 1
        else:
            left = mid + 1
    
    # target is not in arr, but left is at the insertion point
    return left
```



**Q2:** Write the binary search template for sorted array with duplicates for the following - **When the search ends,** `left` **points to the leftmost insertion position of** `target`  while maintaining sorted order.

**Solution**:

```python
def binary_search(arr, target):
    left = 0
    right = len(arr)

    while left < right:
        mid = (left + right) // 2

        if arr[mid] >= target:
            right = mid
        else:
            left = mid + 1

    return left
```



**Q3**: Write the binary search template for sorted array with duplicates for the following - **When the search ends,** `left` **points to the rightmost insertion position of** `target` while maintaining sorted order.

**Solution**:

```python
def binary_search(arr, target):
    left = 0
    right = len(arr)

    while left < right:
        mid = (left + right) // 2

        if arr[mid] > target:
            right = mid
        else:
            left = mid + 1

    return left
```

