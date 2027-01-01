# Chap 1 | Hashing

## Data Structures 

- **Data Structure:** A format for organising data efficiently.
- Two main components:
  - **Interface (How to use)**
    - Defines available operations, inputs and expected outputs.
    - Acts as a contract for interacting with the data structure.
    - Example (list): `append()`, `insert()`, `remove()`
  - **Implementation (How it works)**
    - Defines how data is stored and operations are performed internally.
    - Example (Dynamic Array): memory allocation, tracking size, resizing and shifting elements.

Note ➡️ **Interview Focus:** Understand and use built-in data structure interfaces. Know basic implementation concepts, but don't memorise internal details or implement them from scratch unless required.

## Hash Function

### Hashing 

- **Hash Function:** A deterministic function that converts an input (**key**) into an integer within a fixed range `[0, x - 1]`

- Same key always produces the same hash value

- **Example : Simplified string hash function**

  1. Initialise `total = 0`.

  2. Iterate through each character:

     - Convert it to its alphabet position (`a = 1`, `b = 2`, etc.).
     - Multiply by its 1-based string position (`index + 1`).
     - Add the result to `total`

  3. Apply modulo `x` to restrict the result to `[0, x - 1]`

     ```math
     
     \text{hash} = total \bmod x
     
     ```

- **Example:** `"abc"` → \(1(1)+2(2)+3(3)=14\). If \(x=10\), hash = `4`.

Note ➡️ This is an illustrative, inefficient hash function, not a practical implementation.

## What's the point of hash function ? 

### Hash maps(Hash Tables/Dictionaries)

- **Hash Map:** An unordered data structure that stores **key-value pairs**.(Python Preserves insertion order)
- Combines a hash function with an array to map keys to values.
  - Arrays: `index → value`
  - Hash Maps: `key → value`
- Hash functions convert keys into integer indices, allowing keys beyond ordinary integer indices.
- **Keys:** Generally immutable (language-dependent).In Python Keys must be immutable
- **Values:** Can be any data type.

### Operations(Average Case):

- Insert / Add: O(1)
- Remove: O(1)
- Update value: O(1)
- Check key existence: O(1)
- Access value by key: O(1)

### **Iteration:**

- Can iterate over keys and values.
- Order is not necessarily guaranteed by the data structure; behaviour depends on the language and implementation.
- Python dictionaries preserve insertion order.

### Ordered vs Unordered

- **Ordered:** Remembers insertion order.
- **Unordered:** Does not guarantee insertion order.

## Hashmaps vs Dictionaries

### Advantages of Hashmaps over arrays

- Average O(1) operations
- No need to know the maximum key size in advance.
- Store key-value pairs using hashable keys.

### Disadvantages /Trade-offs of Hashmaps over arrays

- **Overhead:** Hashing keys adds computational overhead; for small inputs, a list may be faster.
- **Space:** Dictionaries generally use more memory than lists.
- **Resizing:** Dictionaries may allocate extra capacity and reorganise entries as they grow.

### Important Complexity Details

- Dictionary operations are average O(1) with respect to the number of stored entries n.
- Hashing a string of length m can take O(m).
- Therefore, O(1) dictionary operations do not necessarily mean the entire operation is independent of key size.

## HashSets

- **HashSet (**`set`  in python): An unordered collection of unique elements implemented using hashing.

- Stores elements only, unlike Hashmaps (dictionaries in python) which store key-value pairs.

- **Uniqueness:** Duplicate elements are ignored; adding the same element repeatedly does not increase its count.

  ```python
  s = set()
  
  s.add(10)
  s.add(10)       # Duplicate ignored
  
  print(10 in s)  # True
  print(len(s))   # 1
  ```


## Arrays as Dictionary Keys(Python)

- **Problem:** Lists are mutable and therefore cannot be used as dictionary keys.

- **Solution:** Convert the list into an immutable tuple using `tuple(arr)`.

  ```python
  arr = [1, 51, 163]
  
  key1 = tuple(arr)       # (1, 51, 163)
  
  dic = {}
  dic[key1] = "value"
  ```

- Note ➡️

  - Tuples are immutable, but are hashable only if **all their elements are hashable**

  - A tuple containing a mutable object like a `list` or `set`is unhashable.

  - Dictionary keys must be hashable.

    ```python
    (1, 2, 3)       # Hashable
    (1, "hello")    # Hashable
    (1, [2, 3])     # Unhashable
    (1, {2, 3})     # Unhashable
    ```

  - **Key Takeaway**: A tuple is usable as a dictionary key only if every element inside it is hashable.

## Interface

```python
# Declaration: a hash map is declared like any other variable. The syntax is {}
hash_map = {}

# If you want to initialize it with some key value pairs, use the following syntax:
hash_map = {1: 2, 5: 3, 7: 2}

# Checking if a key exists: simply use the `in` keyword
1 in hash_map # True
9 in hash_map # False

# Accessing a value given a key: use square brackets, similar to an array.
hash_map[5] # 3

# Adding or updating a key: use square brackets, similar to an array.
# If the key already exists, the value will be updated
hash_map[5] = 6

# If the key doesn't exist yet, the key value pair will be inserted
hash_map[9] = 15

# Deleting a key: use the del keyword. Key must exist or you will get an error.
del hash_map[9]

# Get size
len(hash_map) # 3

# Get keys: use .keys(). You can iterate over this using a for loop.
keys = hash_map.keys()
for key in keys:
    print(key)

# Get values: use .values(). You can iterate over this using a for loop.
values = hash_map.values()
for val in values:
    print(val)
```

