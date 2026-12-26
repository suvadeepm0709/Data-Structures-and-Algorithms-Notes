# Anki ➡️ Chap 5 | Sorting

Tag ➡️ 05-sorting

**Q1**: What does `list.sort()` do and what is its Time Complexity ? 

**Solution**:

sorts a list in-place in ascending order (lexicographically for strings)
Time : O(nlogn)
Space : O(n)

**Q2**: Write the function signature of `.sort()` 

**Solution**:

```python
def sort(key=None, reverse=False) -> None:
```

- `key` parameter allows us to customize the sorting order
- `reverse` parameter is a boolean value that determines whether the list should be sorted in *descending order*. By default, it is set to `False`.

**Q3**: How can we sort the list in descending order ? 

```python
elements = [5, 3, 6, 2, 1]
```

**Solution**:

```python
elements = [5, 3, 6, 2, 1]

elements.sort(key=None, reverse=True)

print(elements) # [6, 5, 3, 2, 1]
```

We can actually omit the `key` parameter and only pass the `reverse` parameter, by using a feature of Python called *keyword arguments*.

```python
elements.sort(reverse=True)
```

**Q4**: Sort the list based on the length of each word in the list

```python
words = ["apple", "banana", "kiwi", "pear", "watermelon", "blueberry", "cherry"]
```

**Solution**: 

key parameter allows to customize the sorting order , the key parameter returns a value to be used for sorting

```python
def get_word_length(word: str) -> int:
    return len(word)

words = ["apple", "banana", "kiwi", "pear", "watermelon", "blueberry", "cherry"]

words.sort(key=get_word_length)

print(words) # ['kiwi', 'pear', 'apple', 'banana', 'cherry', 'blueberry', 'watermelon']
```

**Q5**: Sort the list based on the length of each word in the list using a lambda function

```python
words = ["apple", "banana", "kiwi", "pear", "watermelon", "blueberry", "cherry"]
```

**Solution**:

Lambda Function

- We can use a lambda function to customise the sorting of a python list

- Lambda function to sort a list of words by their length

  ```python
  words = ["apple", "banana", "kiwi", "pear", "watermelon", "blueberry", "cherry"]
  
  words.sort(key=lambda word: len(word))
  
  print(words) # ['kiwi', 'pear', 'apple', 'banana', 'cherry', 'blueberry', 'watermelon']
  ```

- Synatax

  - The keyword `lambda`.
  - The input variable `word`. We can use any variable name here.
  - The colon `:`, after which we define the function body.
  - The expression `len(word)`, which is the return value of the function.

**Q6**: What is the difference between `.sort()` and `.sorted()`

**Solution**:

`.sorted()` ➡️ returns a new list with the elements sorted in the specified order ,The original list remains unchanged 
`.sort()` ➡️ sorts in place 