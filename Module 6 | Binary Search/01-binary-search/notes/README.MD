# Chap 1 | Binary Search

## Binary Search

### Defination

- A search algorithm with O(log n) **worst-case time complexity**
- The search space usually needs to be sorted.

### What it can do ? 

- Given a sorted array `arr` and an element `x`, binary search can:
  - Find the index of `x`, if present.
  - Find the first or last insertion position of `x` while maintaining sorted order.
- **Complexity:** O(log n) time and O(1) space.

### Core Idea

- Check the middle element of the current search space.
- If it is too small, discard the left half.
- If it is too large, discard the right half.
- Repeat until the element is found or the search space is exhausted.

### Algorithm

1. Initialize `left = 0` and `right = len(arr) - 1` (inclusive bounds).
2. While `left <= right`:
   1. Calculate `mid = (left + right) // 2`.
   2. If `arr[mid] == x`: return the index.
   3. If `arr[mid] > x`: set `right = mid - 1`.
   4. If `arr[mid] < x`: set `left = mid + 1`.
3. If the element is not found, `left` gives its insertion position

### Complexity

- **Time:** O(log n) — The search space is halved at every iteration.
- **Space:** O(1) — Constant extra space.

## Templates

### Template for without duplicates

Note ➡️ try to think the target is on the left side and we will first do `arr[mid]> target` 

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

### Target with duplicates

**When the search ends,** `left` **points to the leftmost insertion position of** `target` **(before any existing duplicates) while maintaining sorted order.**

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

**When the search ends,** `left` **points to the leftmost insertion position of** `target` **(before any existing duplicates) while maintaining sorted order.**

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

