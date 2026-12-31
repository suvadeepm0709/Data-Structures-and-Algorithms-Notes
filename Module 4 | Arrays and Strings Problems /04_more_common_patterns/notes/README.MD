# More Common Patterns

## String Building

### Concept

- Python strings are **immutable**. Concatenation creates a new string instead of modifying the existing one.
- Repeated string concatenation inside a loop can result in O(n²) time complexity.

### Why O(n²)?

- When building a string one character at a time, previously existing characters may need to be copied again during each concatenation.

- For a string of length `n`:

  ```math
  1 + 2 + 3 + \cdots + n
  = \frac{n(n+1)}{2}
  ```

  **Time Complexity:** O(n²)

### Optimized Approach: List + join()

- Instead of repeatedly concatenating strings:

  - Create an empty list.
  - Append each character to the list (amortized O(1) per append).
  - Use `"".join()` to combine the characters (O(n)).

  **Implementation:**

  ```python
  def build_string(s):
      result = []
  
      for char in s:
          result.append(char)
  
      return "".join(result)
  ```

- **Complexity:**

  - Time: O(n)
  - Space: O(n)

- **Key Takeaway:** Use a list and `"".join()` when building strings incrementally.

---

## Subarrays, Substrings, Subsequences & Subsets

### Subarray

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

### Substring

A **contiguous** section of a string.
- Characters must appear in their original relative order.

**Example:**

Given: `"abcd"`

Valid substrings:
- `"ab"`
- `"bc"`
- `"bcd"`

Invalid:
- `"ac"` (not contiguous)

###  Subsequence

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

### Subset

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

| Concept     | Contiguous? | Order matters? |
| ----------- | ----------- | -------------- |
| Subarray    | Yes         | Yes            |
| Substring   | Yes         | Yes            |
| Subsequence | No          | Yes            |
| Subset      | No          | No             |

**Key Takeaway:**
- Subarray / Substring → Contiguous.
- Subsequence → Order preserved, gaps allowed.
- Subset → Order and contiguity do not matter



