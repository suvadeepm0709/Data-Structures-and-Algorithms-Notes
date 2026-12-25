# Stacks and Queues

**Q1**: How can we implement a stack in Python without a dedicated Stack data structure ? 

**Solution**:

Use Python's built in list 

- Examples

  - `append()` ➡️ Push an element 

  - `pop()` ➡️ Remove the top element

  - `my_list[-1]` ➡️ Peek at the top element

**Q2**: Complete the table 

| We want to perform the following stack operations        | Which method will we use ? | What will be the time complexity of the method you are using ? |
| -------------------------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| push an element onto the stack                           |                            |                                                              |
| remove an return the top element from the stack          |                            |                                                              |
| Access the  top element of the stack without removing it |                            |                                                              |
| Check if the stack is empty                              |                            |                                                              |

**Solution**:

| We want to perform the following stack operations        | Which method will we use ? | What will be the time complexity of the method you are using ? |
| -------------------------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| push an element onto the stack                           | `append()`                 | `O(1)`                                                       |
| remove an return the top element from the stack          | `pop()`                    | `O(1)`                                                       |
| Access the  top element of the stack without removing it | `my_list[-1]`              | `O(1)`                                                       |
| Check if the stack is empty                              | `len(my_stack) > 0`        | `O(1)`                                                       |

Example of how we can use to check if the stack is empty 

```python
stack = [1,2]
while len(stack) > 0
	print(stack.pop())
```

