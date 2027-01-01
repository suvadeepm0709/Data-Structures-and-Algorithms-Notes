# Hashing

**Q1**: What is a hash function ? 

**Solution**:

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

**Q2**: What is a hash map ? 

**Solution**: 

- An unordered data structure that stores key-value pairs
- Python preserves insertion order

**Q3**: Are Keys of a hash map mutable or immutable ? 

**Solution**: 

- Keys : Generally immutable (language dependent)
- In Python keys must be immuatble

**Q4**: What data types are the values of a hash map ? 

**Solution**:

- values can be of any data type 

**Q5**: What are the time complexities of the following operations in a hash map ? 

| Operations          | Time Complexity |
| ------------------- | --------------- |
| Insert /add         |                 |
| Remove              |                 |
| Update value        |                 |
| Check Key Existance |                 |
| Access value by key |                 |

**Solution**: 



| Operations          | Time Complexity |
| ------------------- | --------------- |
| Insert /add         | O(1)            |
| Remove              | O(1)            |
| Update value        | O(1)            |
| Check Key Existance | O(1)            |
| Access value by key | O(1)            |

**Q6**: Ordered vs Unordered data structure 

**Solution**:

Ordered - remembers insertion order 

Unordered - does not gurantee insertion order

**Q7**: Is order guranteed when we iterate over a hash map ? 

**Solution**:

- order is not necessarily guranteed by the data structure 
- Python dictionaries preserve insertion order

**Q8**: What are the advantages of Hashmaps over arrays ? 

**Solution**:

- Average O(1) operations
- No need to know the maximum key size in advance.
- Store key-value pairs using hashable keys.

**Q9**: What are the disadvantages/trade-offs of hashmaps over arrays ? 

**Solution**:

- **Overhead:** Hashing keys adds computational overhead; for small inputs, a list may be faster.
- **Space:** Dictionaries generally use more memory than lists.
- **Resizing:** Dictionaries may allocate extra capacity and reorganise entries as they grow.

**Q10**: What is a hashset ? 

**Solution**:

- **HashSet (**`set`in python):An unordered collection of unique elements implemented using hashing.

- Stores elements only, unlike dictionaries which store key-value pairs.

- **Uniqueness:** Duplicate elements are ignored; adding the same element repeatedly does not increase its count.

  ```python
  s = set()
  
  s.add(10)
  s.add(10)       # Duplicate ignored
  
  print(10 in s)  # True
  print(len(s))   # 1
  ```


**Q11**: Can we use an array as a key in a hashmap ? 

**Solution**:

- We cannot use an array as a key in a hashmap as , hashmap keys need to be immutable and arrays are mutable

