# Linked List(Anki Notes)

**Card 1** : Linked List Basics

**Q1**: What is a Node in a Linked List ? 

**Solution**:

- An element containing data and additional information

**Q2**: How does a Linked List store data ? 

**Solution**:

- in an ordered manner using node objects 

**Q3**: What does the `next` pointer reference ? 

**Solution**:

- The next node in the Linked List 

**Q4**: What is the `head` of a Linked List ? 

**Solution**:

The first node in the Linked List

**Q5**: Why should we maintain a reference to the head ? 

**Solution**:

It allows us to reach all nodes in the linked list

**Q6**: In a singly linked list , can we traverse backwards ? 

**Solution**:

No. Each node's `next` pointer references only the next node

---

**Card 2 **: Advantages and disadvantages of Linked Lists compared to arrays

**Q1**: What are the advantages of Linked Lists compared to arrays ? 

**Solution**:

- **O(1) insertion and deletion:** At any position, provided a reference to the required node is available.
- **Dynamic size:** No fixed size; nodes can be added as needed.Dynamic arrays have an allocated capacity and may need expensive resizing when that capacity is exceeded.
- Note ➡️
  - Without a reference to the required node, insertion/deletion takes O(n) because traversal from the head is necessary.
  - Dynamic arrays also require O(n) for insertion/deletion at an arbitrary position.

**Q2**: Disadvantages of Linked Lists compared to arrays 

**Solution**:

- **No random access:** Accessing an element by position requires O(n) traversal from the head. Arrays provide O(1) indexing.
- **Extra memory overhead:** Each node requires additional storage for pointers.

---

**Card 3**: Mechanics of a linked list 

**Q1**: Consider the following linked list `0 -> 1 -> 2` and we perform the following operations on the linked list 

```python 
ptr = head 
head = head.next
head = None
```

What happens to `ptr` when head is reassigned ? 

**Solution**:

`ptr` continues referencing the original node .Reassigning head does not change `ptr` 

**Q2**: if we have multiple `.next` for example `head.next.next.next.next` everything before the final `.next` refers to what ? 

**Solution**:

if we have multiple `.next` for example `head.next.next.next.next` everything before the final `.next` refers to one node  ? 

**Q3**: Practise traversal by finding the sum of a linked list 

```python
class ListNode:
	def __init__(self,val):
		self.val = val
		self.next = None


def get_sum(head):
```

**Solution**:

```python
def get_sum(head):
    ans = 0
    dummy = head
    while dummy:
        ans += dummy.val
        dummy = dummy.next
    
    return ans
```

**Q4**: Suppose we have a node say `node_to_add` which we have to insert at a point say `i` .We have been given the `prev_node` the node at `i-1`.Write the code to insert the `node_to_add` at position i 

```python
class ListNode:
  def __init__(self,val):
    self.val = val
    self.next = None
  def add_node(prev_node,node_to_add):
```

**Solution**:

```python
class ListNode:
  def __init__(self,val):
    self.val = val
    self.next = None
  def add_node(prev_node,node_to_add):
    node_to_add.next = prev_node.next
		prev_node.next = node_to_add
```

The following image illustrate the point 

![02_linked_list_insertion](../../assets/02_linked_list_insertion.png)

**Q5**: Suppose we have been given the pointer to the node at position `i-1` .We have to delete the node at position `i` . Complete the function `delete_node` which will delete the node at position `i`

**Solution**:

```python 
class ListNode:
  def __init__ (self,val):
    self.val = val
    self.next = None
#Let prev_node be the node at position i-1
def delete_node(prev_node):
```

**Solution**:

```python
class ListNode:
  def __init__ (self,val):
    self.val = val
    self.next = None
#Let prev_node be the node at position i-1
def delete_node(prev_node):
    prev_node.next = prev_node.next.next
```

Note ➡️

When we have a reference to the node at `i-1` then deletion is O(1) .However without that reference we need to obtain the reference by iterating from the head , which for an arbitrary position is O(n) 
