# Stacks and Queues

**Card 1**: Stacks 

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

---

**Card 2**: Queues 

**Q1**: What is a queue in Python and which data structure can we use to implement it?

**Solution**:

Python provides the `deque` class from the `collections` module to implement a queue.

- `deque` stands for double-ended queue.
- It allows us to insert and remove elements efficiently from either end.

```python
from collections import deque

queue = deque()
```

**Q2**: Complete the table.

| **We want to perform the following queue operations** | **Which method will we use?** | **Time Complexity** |
| ----------------------------------------------------- | ----------------------------- | ------------------- |
| Enqueue an element at the right side                  |                               |                     |
| Remove and return the leftmost element                |                               |                     |
| Access the leftmost element without removing it       |                               |                     |
| Access the rightmost element without removing it      |                               |                     |
| Enqueue an element at the left side                   |                               |                     |
| Remove and return the rightmost element               |                               |                     |
| Check the number of elements in the queue             |                               |                     |
| Access an arbitrary element using an index            |                               |                     |

**Solution**:

| **We want to perform the following queue operations** | **Which method will we use?** | **Time Complexity** |
| ----------------------------------------------------- | ----------------------------- | ------------------- |
| Enqueue an element at the right side                  | `append()`                    | `O(1)`              |
| Remove and return the leftmost element                | `popleft()`                   | `O(1)`              |
| Access the leftmost element without removing it       | `queue[0]`                    | `O(1)`              |
| Access the rightmost element without removing it      | `queue[-1]`                   | `O(1)`              |
| Enqueue an element at the left side                   | `appendleft()`                | `O(1)`              |
| Remove and return the rightmost element               | `pop()`                       | `O(1)`              |
| Check the number of elements in the queue             | `len(queue)`                  | `O(1)`              |
| Access an arbitrary element using an index            | `queue[i]`                    | `O(n)`              |

**Q3**: How can we check whether a queue is empty using `len()`?

**Solution**:

We can use `len(queue) > 0` to check whether the queue contains elements.

```python
from collections import deque

queue = deque([1, 2])

while len(queue) > 0:
    print(queue.popleft())
```

Output:

```bash
1
2
```

Time Complexity of `len(queue)`: `O(1)`.

**Q4**: What is the difference between `pop()` and `popleft()` in Python's deque?

**Solution**:

- `pop()` ➡️ Removes and returns the rightmost element.
- `popleft()` ➡️ Removes and returns the leftmost element.

Both have a time complexity of `O(1)`.

```python
from collections import deque

queue = deque([1, 2, 3, 4])

queue.pop()      # Returns 4
queue.popleft()  # Returns 1
```

**Q5**: How can we access elements at both ends of a deque without removing them?

**Solution**:

- `queue[0]` ➡️ Accesses the leftmost element.
- `queue[-1]` ➡️ Accesses the rightmost element.

Both operations have a time complexity of `O(1)`.

```python
from collections import deque

queue = deque([1, 2, 3, 4])

leftmost = queue[0]    # 1
rightmost = queue[-1]  # 4
```

