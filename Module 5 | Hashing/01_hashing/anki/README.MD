# Chap 1 | Hashing(Anki Notes) 

Anki Tag ➡️ 01-hashing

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

- Hash map combines a hash function with an array to map keys to values 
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

**Q2**: When we iterate over a hash map (dict in python) is insertion preserved and in general what happens is insertion order preserved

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

**Q9**: What are the disadvantages /Trade-offs of hashmaps over arrays ? 

**Solution**:

- **Overhead:** Hashing keys adds computational overhead; for small inputs, a list may be faster.
- **Space:** Dictionaries generally use more memory than lists.
- **Resizing:** Dictionaries may allocate extra capacity and reorganise entries as they grow.

**Q10**: Python dictionary operations (lookup, insertion, deletion) are average __________ with respect to the number of stored entries (n). However, hashing a string key of length m can take _____________, so the overall operation is not necessarily independent of _________

**Solution**:

Python dictionary operations (lookup, insertion, deletion) are average **O(1)** with respect to the number of stored entries (n). However, hashing a string key of length m can take **O(m)**, so the overall operation is not necessarily independent of **key size**

**Q11**: What is a Hashset (set in Python) ? 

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


**Card 12**: 

**Q1**: Lists are mutable and therefore cannot be used as dictionary keys .So what is the solution in Python ? 

**Solution**:

- Convert the list into an immutable tuple using `tuple(arr)`

  ```python
  arr = [1, 51, 163]
  
  key1 = tuple(arr)       # (1, 51, 163)
  
  dic = {}
  dic[key1] = "value"
  ```

**Q2**: A tuple is hashable only if _____________. A tuple containing a mutable object like a \________ is unhashable.

**Solution**:

A tuple is hashable only if **all its elements are hashable**. A tuple containing a mutable object like a **list or set** is unhashable.

**Q3**: Python dictionary keys must be ____________. Therefore, a tuple like `(1, 2, 3)` is a valid key, but `(1, [2, 3])` is ____________.

**Solution**:

Python dictionary keys must be **hashable**. Therefore, a tuple like `(1, 2, 3)` is a valid key, but `(1, [2, 3])` is **not a valid key**.

**Card 13**: Interface

###### Declaration and Initialisation

**Q1**: Declare an empty dictionary 

**Solution**:

`dic ={}`

**Q2**: Declare a dictionary with the following key value pairs : 1: 2, 5:3 , 7:2 

**Solution**:

`dic ={1:2,5:3,7:2}`

###### Checking Key Existance

**Q3**:

```python
my_dic = {1:2,5:3,7:2}
```

How can we check whether key 5 exists in the dictionary and also tell the Time Complexity of the operation

**Solution**:

```python
my_dict ={1:2,5:3,7:2}
print(5 in my_dict) # True as Key 5 exists in the dictionary
```

Time :O(1)

Note ➡️ Accessing a non-existent key raises `KeyError`

###### Insertion and updating

**Q4**:

Use ___________ to insert or update a dictionary entry.

- If the key exists → _____________
- If the key doesn't exist → _____________

Average TC: ____________

**Solution**:

Use **`dic[key] = value`** to insert or update a dictionary entry.

- If the key exists → **its value is updated.**
- If the key doesn't exist → **a new key-value pair is inserted**

Average TC: **O(1)**

###### Deleting Key Value pairs

Use ____________ to remove a key-value pair from a dictionary.

Average TC: _________.

If the key doesn't exist, Python raises _________.

**Solution**:

 Use **`del dic[key]`** to remove a key-value pair from a dictionary.

Average TC: **c2::O(1)**.

If the key doesn't exist, Python raises **`KeyError`**.

###### Dictionary Length

Use _________ to get the number of key-value pairs in a dictionary.

TC: ___________

**Solution**:

Use **`len(dic)`** to get the number of key-value pairs in a dictionary.

TC: **O(1)**

###### Iterating 

iterate over the keys and values in the given dictionary and state the time and space complexity 

```python 
my_dict = {1:5,3:2,7:3}

```

**Solution**:

```python
my_dict = {1:5,3:2,7:3}

keys = my_dict.keys()
for key in keys:
	print(key)



values = my_dict.values()
for value in values:
	print(value)
```

Time :O(n)
