# Tuples

Anki ➡️04-tuples

**Q1**: Are tuples immutable or mutable in Python 

**Solution**:

- immutable - once  created , their elements can not be changed 

**Q2**:How do we create a tuple ? 

**Solution**:

```python
my_tuple = (4,5,6)
print(my_tuple) # Output : (4,5,6)
```

**Q3**: Can we index a tuple ? 

**Solution**:

yes we can index tuples like a list

```python
my_tuple = (4,5,6)
print(my_tuple[0]) # Output : 4 
```



**Q4**: Does slicing a tuple modify the original tuple ? 

**Solution**:

No slicing creates a new tuple containing the specified elements 

Example : (4,5,6)[1:] ➡️ (5,6)

**Q5**: Why does the following code raise an error ? 

```python
my_tuple = (4,5,6)
my_tuple[0] = 7 # Raises an error 
```

**Solution**:

since we can't modify a tuple the following code will raise an error

