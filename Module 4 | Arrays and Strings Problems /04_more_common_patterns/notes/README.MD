# More Common Patterns

## O(n) string building

- Python strings are **immutable**. Concatenation creates a new string instead of modifying the existing one.
- Repeated string concatenation inside a loop can result in O(n²) time complexity because previously existing characters are copied again.

​	**Example**:

```python
result = ""

for char in "HELLO":
    result += char
```

​	**Total operations:**

$$
1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}
$$

​	**Time Complexity:** \[O(n^2)\]

### Optimized Approach 

- Declare an empty list.

- Use `append()` to add characters. Each append takes amortized O(1) time.

- After building the list, use `"".join()` to combine the characters into a string. This takes O(n).

  **Code:**

  ```python
  def build_string(s):
      arr = []
  
      for c in s:
          arr.append(c)
  
      return "".join(arr)
  ```

​	**Time Complexity:** \[O(n)$\] 

## Subarrays/Substrings , subsequences , and subsets

### Subarray 

- contiguous section of an array or string

### Subsequences

- set of elements of an array/string that keeps the same relative order but doesn't need to be contiguous .For example subsequences of `[1,2,3,4]` include : `[1,3], [4],[],[2,3]` but not `[3,2],[5],[4,1]`

### Subsets

- A subset is any set of elements from the original array or string .The order doesn't matter and the element don't need to be beside each other .For example , given `[1,2,3,4]` all of these are subsets : `[3,2], [4,1,2] , [1]` 
- Note ➡️ subsets that contain the same elements are usually considered the same so `[1,2,4]` is the same subset as `[4,1,2]` 



````
# More Common Patterns

## 1. String Building

### Concept
- Python strings are **immutable**. Concatenation creates a new string instead of modifying the existing one.
- Repeated string concatenation inside a loop can result in O(n²) time complexity.

### Why O(n²)?
When building a string one character at a time, previously existing characters may need to be copied again during each concatenation.

For a string of length `n`:

$$
1 + 2 + 3 + \cdots + n
= \frac{n(n+1)}{2}
$$

**Time Complexity:** O(n²)

### Optimized Approach: List + join()

Instead of repeatedly concatenating strings:

1. Create an empty list.
2. Append each character to the list (amortized O(1) per append).
3. Use `"".join()` to combine the characters (O(n)).

**Implementation:**

```python
def build_string(s):
    result = []

    for char in s:
        result.append(char)

    return "".join(result)
```

**Complexity:**
- Time: O(n)
- Space: O(n)

**Key Takeaway:** Use a list and `"".join()` when building strings incrementally.

---

## 2. Subarrays, Substrings, Subsequences & Subsets

These concepts describe different ways of selecting elements from an array or string.

### 2.1 Subarray

- A **contiguous** section of an array.
- Elements must appear in their original relative order.

**Example:**

Given: `[1, 2, 3, 4]`

Valid subarrays:
- `[1, 2]`
- `[2, 3, 4]`
- `[3]`

Invalid:
- `[1, 3]` (not contiguous)

### 2.2 Substring

- A **contiguous** section of a string.
- Characters must appear in their original relative order.

**Example:**

Given: `"abcd"`

Valid substrings:
- `"ab"`
- `"bc"`
- `"bcd"`

Invalid:
- `"ac"` (not contiguous)

### 2.3 Subsequence

- A sequence obtained by deleting zero or more elements from an array or string.
- Maintains the original relative order.
- Does not need to be contiguous.

**Example:**

Given: `[1, 2, 3, 4]`

Valid subsequences:
- `[1, 3]`
- `[2, 3, 4]`
- `[4]`
- `[]`

Invalid:
- `[3, 2]` (changes relative order)

### 2.4 Subset

- A collection of elements selected from the original set.
- Elements do not need to be contiguous.
- Order does not matter.

**Example:**

Given: `[1, 2, 3, 4]`

Valid subsets:
- `[3, 1]`
- `[4, 1, 2]`
- `[1]`
- `[]`

**Important:**
- Subsets containing the same elements are considered identical regardless of order.
- `[1, 2, 4]` and `[4, 1, 2]` represent the same subset.

### Quick Comparison

| Concept | Contiguous? | Order matters? |
|---|---|---|
| Subarray | Yes | Yes |
| Substring | Yes | Yes |
| Subsequence | No | Yes |
| Subset | No | No |

**Key Takeaway:**
- Subarray / Substring → Contiguous.
- Subsequence → Order preserved, gaps allowed.
- Subset → Order and contiguity do not matter.
````

