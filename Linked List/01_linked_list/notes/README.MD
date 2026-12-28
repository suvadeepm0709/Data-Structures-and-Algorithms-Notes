# Linked Lists

## Basics

- Node 
  - An element containing data and additional information 
- Linked List 
  - Stores data in an ordered manner using **node objects**.
  - Each node has a `next` pointer referencing the next node in the sequence.

## Example of a simple linked list

![01-linked-list](../../assets/01-linked-list.png)

```python
class ListNode:
    def __init__(self, val):
        self.val = val
        self.next = None
    
one = ListNode(1)
two = ListNode(2)
three = ListNode(3)
one.next = two
two.next = three
head = one
```

- Here's some example code for creating a linked list to represent the data `1 --> 2 --> 3`. As we can see, the class that defines a node has a field `val` which will hold the data, and a `next` pointer which references the next node. In the code, we are creating three nodes, one for each number, then setting the `next` pointers accordingly
- We call the node with the `1` the **head** because it is the start of the linked list. Usually, we will want to keep a reference to the head. This is because the head is the only node from where we can reach all elements in the linked list (you might have noticed that we can't go backward), so by keeping a reference to it, we ensure that you never "lose" any elements.

---

## Advantages of Linked Lists compared to arrays 

- **O(1) insertion and deletion:** At any position, provided a reference to the required node is available.
- **Dynamic size:** No fixed size; nodes can be added as needed.Dynamic arrays have an allocated capacity and may need expensive resizing when that capacity is exceeded.
- Note ➡️
  - Without a reference to the required node, insertion/deletion takes O(n) because traversal from the head is necessary.
  - Dynamic arrays also require O(n) for insertion/deletion at an arbitrary position.

---

## Disadvantages of Linked List compared to arrays

- **No random access:** Accessing an element by position requires O(n) traversal from the head. Arrays provide O(1) indexing.
- **Extra memory overhead:** Each node requires additional storage for pointers.

---

## Mechanics of a Linked list

## Assignment

When we assign a variable to an existing linked list node, it refers to the same object in memory.

Consider the the following linked list : `0 -> 1 -> 2` and we perform the following operations on the linked list  ➡️

```python
ptr = head
head = head.next
head = None
```

Initial State ➡️

```bash
head
 |
 v
[0] -> [1] -> [2] -> None
```

**Step 1:** `ptr = head`

Both variables reference the same node.

```bash
head ──┐
       v
      [0] -> [1] -> [2] -> None
       ^
       |
      ptr
```

**Step 2:** `head = head.next`

`head` is reassigned to the next node. `ptr` remains unchanged.

```bash
ptr
 |
 v
[0] -> [1] -> [2] -> None
        ^
        |
       head
```

**Step 3:** `head = None`

`head` no longer references a node.

```bash
ptr
 |
 v
[0] -> [1] -> [2] -> None

head = None
```

**Key takeaways**

- `ptr = head` makes both variables reference the same object.
- Reassigning `head` does not change `ptr`.
- `head = None` does not modify the node or its `next` reference.
- The linked list remains accessible through `ptr`.

## Chaining `.next`

If we have multiple `.next`, for example `head.next.next`, everything before the final `.next` refers to one node. For example, given a linked list `1 -> 2 -> 3`, if we have `head` pointing at the first node, and we do `head.next.next`, we are actually referring to `2.next`, because `head.next` is the `2`.

## Traversal 

Iterating forward through a linked list can be done with a simple loop. This is the usual code that you will use to do so: as an example let's get the sum of all values from an integer linked list:

```python
def get_sum(head):
    ans = 0
    dummy = head
    while dummy:
        ans += dummy.val
        dummy = dummy.next
    
    return ans
```

Note ➡️

- The final node's `next` pointer is `null`. Therefore, after doing `head = head.next` at the final node, `head` becomes `null` and the while loop ends.
- Moving to `head.next` is the equivalent of iterating to the next element in an array. 

Note ➡️

- we usually want to keep a reference to the `head` to ensure we can always access any element
- Sometimes, it's better to traverse using a "dummy" pointer and to keep `head` at the head.
- Using the `dummy` pointer allows us to traverse the linked list without losing a reference to the `head`.

## Insertion at a point say i 

Suppose we have a node say `node_to_add` which we have to insert at a point say i . We have been given the `prev_node` the node at i-1 .The following code will insert the `node_to_add` at position i

```python
class ListNode:
  def __init__(self,val):
    self.val = val
    self.next = None
  def add_node(prev_node,node_to_add):
    node_to_add.next = prev_node.next
		prev_node.next = node_to_add
```

The following images illustrate the point

![02_linked_list_insertion](../../assets/02_linked_list_insertion.png)

Note ➡️ it is unusual that we will have a pointer to the node at the position before where we want to perform an operation, but we are writing these functions as a demonstration. Typically we will be doing these operations on the fly, as we iterate through the list. If we don't have a pointer to the desired position at all, we will need to iterate from the `head` until we are at the desired position, which means the operation would be O(n). If we have the pointer already, it's O(1).

## Delete the node at position i 

Lets say we want to delete the node at position i . Suppose we have been given the pointer to the node at position `i-1` say `prev_node` .The following code will delete the node at position `i` 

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
