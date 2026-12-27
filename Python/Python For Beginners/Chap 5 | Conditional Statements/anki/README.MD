# Anki Notes ➡️ Chap 5 | Conditional Statements

Anki ➡️ 05-conditional-statements

**Q1**: Explain the following conditional statements 

- `==`
- `!=`
- `<`
- `>`
- `<=`
- `>=`

**Solution**:

Comparision operators evaluate to `True` or `False` depending on the values we compare

| Comparision Operator | What it Does ?           |
| -------------------- | ------------------------ |
| `==`                 | Equal to                 |
| `!=`                 | Not Equal to             |
| `<`                  | Less than                |
| `>`                  | Greater than             |
| `<=`                 | Less than or Equal to    |
| `>=`                 | Greater than or Equal to |

**Q2**: Is the code correct ? 

```python
if True:
  message ="Hello"
print(message) # This will print "Hello"
```

**Solution**:

if statements do not create a new scope .This means that variables defined inside an if statement are accessible outside of the if statement

```python
if True:
  message ="Hello"
print(message) # This will print "Hello"
```

**Q3**: When is a value considered falsy ? 

**Solution**:

When is a value considered falsy in Python?

A value is falsy if it belongs to one of these three categories:

1. False:
   False, None

2. Zero:
   0, 0.0

3. Empty:
   ""  (empty string)
   []  (empty list)
   ()  (empty tuple)
   {}  (empty dictionary)
   set() (empty set)

Mnemonic: F-Z-E
False → Zero → Empty

