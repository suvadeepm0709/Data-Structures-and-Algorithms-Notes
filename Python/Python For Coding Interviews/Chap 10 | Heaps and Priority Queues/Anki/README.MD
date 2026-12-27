# Chap 10 | Heaps and Priority Queues(Anki Notes)

Tag ➡️ 10-heaps-and-priority-queues

**Card 1**: What is a Heap or Priority Queue ? 

**Solution**:

**Q**: What is a Heap (Priority Queue)?

**Solution**:

A data structure that inserts (`push`) and removes (`pop`) elements based on priority.

**Q**: What is a Min-Heap?

**Solution**:

A heap where the smallest element has the highest priority and is always at the root (index `0`).

Note ➡️ In Python, a heap is a minimum heap by default,

**Q**: How is priority determined in Python's Min-Heap?

**Solution**:

Numbers: smallest value first. Strings: lexicographical order.

---

**Card 2**: Heap operations 

**Q1**: How do you insert an element into a heap in python ? 

**Solution**:

Use `heapq.heappush(heap,element)`

```python
import heapq

heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
print(heap) # [1,3]
print(heap[0]) # 1
```

- The smallest element is always accessible at heap[0].

- Time Complexity: O(log n)}}

**Q2**: How do you remove the smallest element from a heap?

**Solution**:

Use `heapq.heappop(heap)`

```python
import heapq

heap = []

heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 5)
heapq.heappush(heap, 2)

print(heap)  # [1, 2, 5, 3]

smallest = heapq.heappop(heap)

print(smallest)  # 1
print(heap)      # [2, 3, 5]
```

- Time Complexity: O(log n).

- Popping from an empty heap raises IndexError

**Q**: How can we access the element with the smallest priority in a heap ? 

**Solution**:

Access smallest element using `heap[0]`

```python
import heapq

heap = []

heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 5)
heapq.heappush(heap, 2)

print(heap[0])  # 1

print(heap)     # [1, 2, 5, 3]
```



**Q**: What are  the Time and Space Complexities of Heap Operations ? 

**Solution**:

| Operation                             | Time Complexity |
| ------------------------------------- | --------------- |
| heappush()                            | O(log n)        |
| heappop()                             | O(log n)        |
| Access smallest element using heap[0] | O(1)            |
| Heap Space Complexity                 | O(n)            |

---

**Card 3 **: Heapify 

**Q1**: What is `heapify()` in Python and how do you use it ? 

**Solution**:

The heapq.heapify() function transforms an existing list into a valid heap

A min heap is created by default, where the smallest element is at index 0.

```python
import heapq

heap = [4, 2, 5, 3, 1]
heapq.heapify(heap)

while heap:
    print(heapq.heappop(heap))
```

```bash
Output:
1
2
3
4
5
```

**Q2**: What is the time complexity of heapq.heapify(), and how does it compare to inserting elements one by one?

**Solution**:

heapq.heapify(): O(n)

Pushing n elements individually using heappush(): O(n log n).

Therefore, heapify() is more efficient when converting an existing list into a heap.

---

**Card 4**: Max Heap

**Q**: What is a max heap, and how can we simulate one in Python?

**Solution**:

Python does not have a built-in max heap implementation.

We can simulate a max heap by negating values before inserting them into a min heap.

The largest original value becomes the smallest negated value and therefore appears at the top of the heap

**Q**: How do you insert and remove elements from a max heap in Python?

**Solution**: 

Negate values before pushing them and negate them again after popping

```python
import heapq

nums = [4, 2, 3, 5]
max_heap = []

for num in nums:
    heapq.heappush(max_heap, -num)

while max_heap:
    top = -heapq.heappop(max_heap)
    print(top)
```

Output ➡️

```

5
4
3
2}}
```

---

**Card 5**: Custom Heap

**Q1**: What is a custom heap in Python, and how can we simulate custom priorities?

**Solution**:

Python's heapq module does not have a custom key parameter.

We can simulate custom priorities by using tuples as heap elements.

Python uses the first element of a tuple as the priority

**Q2**: How does Python determine priority when tuples are stored in a heap?

**Solution**:

Python compares tuples lexicographically.

It first compares the first elements. If they are equal, it compares the second elements, and so on.

**Q3**: How can we create a heap of integers using their absolute values as priorities?

**Solution**:

```python
import heapq
nums = [4, -2, 3, -5]
heap = []

for num in nums:
    pair = (abs(num), num)
    heapq.heappush(heap, pair)

while heap:
    pair = heapq.heappop(heap)
    original_num = pair[1]
    print(original_num)

```

Output ➡️

```

-2
3
4
-5
```

---

**Card 6**: Heap N smalles and Heap N largest

**Q1**: How can we find the N smallest elements in a collection using Python?

**Solution**:

Use `heapq.nsmallest(n, iterable)`

```python
import heapq

my_array = [1, 6, 3, 5, 7, 9, 8, 10, 2, 12]

heapq.nsmallest(3, my_array)  # [1, 2, 3]
heapq.nsmallest(5, my_array)  # [1, 2, 3, 5, 6]
```

The elements are returned in sorted order

**Q2**:How can we find the N largest elements in a collection using Python?

**Solution**:

Use `heapq.nlargest(n, iterable)`

```python
import heapq

my_array = [1, 6, 3, 5, 7, 9, 8, 10, 2, 12]

heapq.nlargest(3, my_array)  # [12, 10, 9]
heapq.nlargest(5, my_array)  # [12, 10, 9, 8, 7]
```

The elements are returned in decreasing order.

**Q3**: What are the time complexities and heap strategies used by heapq.nsmallest() and heapq.nlargest()?

**Solution**:

Time Complexity of both: O(m log n)

n = number of elements to return
m = size of the input

nsmallest():
Uses a max heap of at most n elements, popping the largest when the heap exceeds n.

nlargest():
Uses a min heap of at most n elements, popping the smallest when the heap exceeds n.

