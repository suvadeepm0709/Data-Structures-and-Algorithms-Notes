# Chap 1 | Hashing(Anki Notes) 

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

- **Example:** `"abc"` → (1(1)+2(2)+3(3)=14). If (x=10), hash = `4`.

Note ➡️ This is an illustrative, inefficient hash function, not a practical implementation.

**Q2**: What is a hash map ? 

**Solution**: 

- An unordered data structure that stores key-value pairs 
- Python preserves insertion order 
- Ordered data structure ➡️ remembers insertion order 
- Unordered data structure ➡️ does not gurantee insertion order 

**Q3**: What is the difference between an array and a hash map ? 

**Solution**:

- Combines a hash function with an array to map keys to values 
  - Arrays : `index ➡️ value`
  - Hash Maps : `key ➡️ value`

**Q4**: Does keys need to be mutable or immutable in Python 

**Solution**:

- In Python keys need to be immutable

**Q5**: What data types are the values of a hash map ? 

**Solution**: Values can be of any data type 

**Card6**: 

**Q1**: Ordered vs Unordered data structure 

**Solution**:

Ordered data structure preserves insertion order , unordered data structure does not preserve insertion order

**Q2**: When we iterate over a hash map (dict in python) is insertion preserved and in general also

**Solution**:

- Order is not necessarily guranteed by the data structure 
- in Python insertion is preserved

**Q7**: State the time complexities of the following operations in Python 

| Operations          | Time Complexity |
| ------------------- | --------------- |
| Insert/add          |                 |
| Remove              |                 |
| Update Value        |                 |
| Check Key Existence |                 |
| Access value by key |                 |

**Solution**:

| Operations          | Time Complexity |
| ------------------- | --------------- |
| Insert/add          | O(1)            |
| Remove              | O(1)            |
| Update Value        | O(1)            |
| Check Key Existence | O(1)            |
| Access value by key | O(1)            |



```python
dic ={}
dic["name"] ="Alex"   #insert
dic["name"] = "John"  #Update
print(dic["name"])    #Access
print("name" in dic)  #Check Existance
```

**Q8**: What are the advantages of Hashmaps over arrays ? 

**Solution**:

- Average O(1) operations
- No need to know the maximum key size in advance.
- Store key-value pairs using hashable keys

**Q9**: What are the disadvantages /Trade-offs of hashmaps over arrays ? 

**Solution**:

- **Overhead:** Hashing keys adds computational overhead; for small inputs, a list may be faster.
- **Space:** Dictionaries generally use more memory than lists.
- **Resizing:** Dictionaries may allocate extra capacity and reorganise entries as they grow.

**Q10**: Python dictionary operations (lookup, insertion, deletion) are average __________ with respect to the number of stored entries (n). However, hashing a string key of length m can take _____________, so the overall operation is not necessarily independent of _________

**Solution**:

Python dictionary operations (lookup, insertion, deletion) are average **O(1)** with respect to the number of stored entries (n). However, hashing a string key of length m can take **O(m)**, so the overall operation is not necessarily independent of **key size**

