# Chap 2 | Lists

Anki ➡️02-lists

**Card 1**: are lists mutable in python ?

**Solution**: 

- lists are mutable in python , meaning we can change the values of the elements in the list 

**Card 2**: How can we check whether an element is `in` or `not in` the list and what is the Time Complexity 

**Solution**:

- We can use the `in` and `not in` operator to check whether an element is in or not in the list

  ```python
  my_list = [1,2,3]
  if 2 in my_list:
    print("2 present")
  
    
    
  if 4 not in my_list:
    print("4 not present")
  ```

Time Complexity - O(n)

**Card 3**: What are the 2 ways to loop over a list ? 

**Solution**:

- Method 1

  ```python
  my_list = [1,2,3,4,5]
  for i in range(len(my_list)):
    print(my_list[i])
  
  ```

- Method 2

  ```python
  my_list = [1,2,3,4,5]
  for element in my_list:
    print(element)
  ```

**Card 4**: What does the following functions do in a list - `sum()`, `min()` and `max()`

**Solution**:

| Function | What it does ?                                  |
| -------- | ----------------------------------------------- |
| `sum()`  | returns the sum of all the elements in the list |
| `min()`  | returns the smallest element in the list        |
| `max()`  | returns the largest element in the list         |

**Card 5**: Write the outputs 

```python
my_list = [1,2,3,4,5]
print(my_list[1:3]) 
print(my_list[:3])
print(my_list[2:]) 
print(my_list[::-1]) 
```

**Solution**:

```python
my_list = [1,2,3,4,5]
print(my_list[1:3]) # Output : [2,3]
print(my_list[:3]) # Output : [1,2,3]
print(my_list[2:]) # Output : [3,4,5]
print(my_list[::-1]) # Output : [5,4,3,2,1]
```

Syntax - start,end(exclusive), step 

**Card 6**: 

| List Operations | What it does ?                                               | Time Complexity | Syntax                                                       |
| --------------- | ------------------------------------------------------------ | --------------- | ------------------------------------------------------------ |
| append()        | adds an element to the end of the list                       | O(1)            | my_list.append(element)                                      |
| pop()           | removes and returns the last element of the list, we can also pass an integer to pop() to remove an element at a specific index | O(1)            | my_list.pop()<br />my_list.pop(index)                        |
| insert          | inserts an element at a specific index in the list, if the index is too large the element will be inserted at the end of the list , if the index is negative the element will be inserted at the begining of the list | O(n)            | my_list.insert(index,element)                                |
| index()         | returns the index of the first occurance of a specific element from the list | O(n)            | my_list.index(element, start,end)<br />element -> the element whose index we want to find(required)<br />start -> starting position of the search (optional, inclusive)<br />end -> ending position of the search(optional,exclusive) |
| remove()        | removes the first occurrence of a specified element from the list | O(n)            | my_list.remove(element)<br />element ➡️ the element to be removed (required) |

**Card 7**:

| Operation | What it does ?                                               | Does it modify the original list ? or a new list is created | Time Complexity  and syntax                                  |
| --------- | ------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------ |
| concat    | concatenates 2 list in python <br /><br />list1 = [1,2,3]<br />list2=[4,5,6]<br />result = list1+list2 #[1,2,3,4,5,6] | new list is created                                         | T: O(n+m)<br />syntax : list1+list2                          |
| extend    | adds the elements of another list to the end of the list<br />my_list = [1,2,3,4]<br />my_list.extend([5,6]) #[1,2,3,4,5,6] | modifies the original list                                  | O(m)<br />where m is the length of new list<br />syntax : list1.extend(list2) |

**Card 8**: Create an list of length 5 containing the elements 0 and state the time complexity of the operation 

**Solution**:

```python
my_list =[0] * 5 #[0,0,0,0,0]
```

Time Complexity - O(n) where n is the size of the resulting list , Here, `n = 5`, so the operation takes O(5) time.

**Card 9**: What are the 3 ways to create shallow copies of a list 

**Solution**:

- Method 1 - using the `copy()` method 

  ```python
  original_list = [1,2,3]
  cloned_list = original_list.copy()
  ```

- Using the slicing syntax 

  ```python
  original_list = [1,2,3]
  cloned_list = original_list[:]
  ```

- Using the `list()` constructor 

  ```python
  original_list =[1,2,3]
  cloned_list = list(original_list)
  ```



**Note:**

- All three methods create a **shallow copy** of the original list.
- A shallow copy creates a new outer list but does not recursively copy nested objects.
- If the original list contains other lists or mutable objects, those nested objects are still shared between the original and copied lists.

**Card 9**: How can we do deep copy  a list ? and also state its Time Complexity 

**Solution**:

- Using `copy.deepcopy()` for deep copies:

  ```python
  import copy
  
  original_list = [[1, 2], [3, 4]]
  
  cloned_list = copy.deepcopy(original_list)
  ```

- Time Complexity - O(n) , where n is the length of the list being copied 

**Card 9**: List Comprehension 

**Q1**: What is list comprehension  ? 

**Solution**:A concise way to create lists using an expression and an iterable 

**Q2**:What is the general syntax for list comprehension ? 

**Solution**:

`[expression for item in iterable]`

**Q3**: How do you create [0,1,2,3,4] using list comprehension ? 

**Solution**:

`[ i for i in range(5)]`

**Q4**: How do you combine two lists element-wise using list comprehension ? 

**Solution**
`[i+j for i,j in zip(arr1,arr2)]`

**Q5**: How do you create a list containing only even numbers using list comprehension ? 

**Solution**:

`[i for i in arr if i%2 ==0]`

**Q6**: What is the time complexity of list comprehension ? 

**Solution**:

O(n) , where n is the number of iterations 



