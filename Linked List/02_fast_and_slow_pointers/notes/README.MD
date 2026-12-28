# Fast and slow pointers

## Core idea 

- Fast and slow pointers is an implementation of the two pointers technique
- The idea is to have two pointers that don't move side by side. This could mean they move at different "speeds" during iteration, begin iteration from different locations, or any other abstract difference.
- When the pointers move at different speeds, usually the "fast" pointer moves two nodes per iteration, whereas the "slow" pointer moves one node per iteration (although this is not always the case). Here's some pseudocode:

```python
# head is the head node of a linked list
def fn(head):
  slow = head
  fast = head
  
  while fast and fast.next:
    #Do something here
		slow = slow.next
    fast = fast.next.next
```

Note ➡️

- The reason we need the while condition to also check for `fast.next` is because if `fast` is at the final node, then `fast.next` is null, and trying to access `fast.next.next` would result in an error (you would be doing `null.next`).

---

**Example 1**: Given the head of a linked list with an **odd** number of nodes `head`, return the value of the node in the middle.

For example, given a linked list that represents `1 -> 2 -> 3 -> 4 -> 5`, return `3`.

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, x):
#         self.val = x
#         self.next = None
def get_middle(head):
```

**Solution**:

```python
def get_middle(head):
    slow = head
    fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    
    return slow.val
```

Time : O(n)

Space :O(1)

**Example 2**: [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/description/)

Given the `head` of a linked list, determine if the linked list has a cycle.

There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the `next` pointer.

**Solution**:

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, x):
#         self.val = x
#         self.next = None

class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow = head
        fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True
        return False
        
```

Time : O(n)

Space :O(1)

**Example 3**: Given the head of a linked list and an integer `k`, return the kth node from the end.

For example, given the linked list that represents `1 -> 2 -> 3 -> 4 -> 5` and `k = 2`, return the node with value `4`, as it is the 2nd node from the end.

```python
def find_node(head, k):
```



**Solution**:

```python
def find_node(head, k):
    slow = head
    fast = head
    for _ in range(k):
        fast = fast.next
    
    while fast:
        slow = slow.next
        fast = fast.next
    
    return slow
```

Time : O(n)

Space :O(1)

**Example 4**: [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/description/)

Given the `head` of a singly linked list, return *the middle node of the linked list*.

If there are two middle nodes, return **the second middle** node.

**Solution**:

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def middleNode(self, head: ListNode | None) -> ListNode | None:
        slow = head
        fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        return slow
        
```

Time : O(n)

Space :O(1)

**Example 5**: [83. Remove Duplicates from sorted list](https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/)
Given the `head` of a sorted linked list, *delete all duplicates such that each element appears only once*. Return *the linked list **sorted** as well*.

**Solution**:

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def deleteDuplicates(self, head: ListNode | None) -> ListNode | None:
        dummy = head
        while dummy and dummy.next:
            if dummy.val == dummy.next.val:
                dummy.next = dummy.next.next
            else:
                dummy = dummy.next
        return head
```

Time : \(O(n)\)

Space :\(O(1)\)

**Example 6**: [2095. Delete the Middle Node of a Linked List](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/description/)

You are given the `head` of a linked list. **Delete** the **middle node**, and return *the* `head` *of the modified linked list*.

The **middle node** of a linked list of size `n` is the `⌊n / 2⌋th` node from the **start** using **0-based indexing**, where `⌊x⌋` denotes the largest integer less than or equal to `x`.

- For `n` = `1`, `2`, `3`, `4`, and `5`, the middle nodes are `0`, `1`, `1`, `2`, and `2`, respectively

**Solution**:

```python
class Solution:
    def deleteMiddle(self, head: ListNode | None) -> ListNode | None:

        if head.next is None:
            return None


        slow = head
        fast = head
        dummy = ListNode(-1)
        dummy.next = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            dummy = dummy.next
        dummy.next = dummy.next.next
        return head
        
```

- **Time:** \(O(n)\)
- **Space:** \(O(1)\)

**Example 7**: [19.Remove Nth Node from End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/description/)

Given the `head` of a linked list, remove the `nth` node from the end of the list and return its head.

**Solution**:

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def removeNthFromEnd(self, head: ListNode | None, n: int) -> ListNode | None:
        dummy = ListNode(0, head)
        slow = dummy
        fast = dummy

        for _ in range(n):
            fast = fast.next

        while fast.next:
            slow = slow.next
            fast = fast.next

        slow.next = slow.next.next

        return dummy.next
```

Time :O(n)

Space :O(1)

**Example 8**: [Remove Duplicates from Sorted List Ⅱ](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/description/)

You are given the `head` of a **sorted** linked list.

Delete all nodes that have **duplicate** numbers, leaving only **distinct** numbers from the original list.

Return the linked list **sorted** as well.

**Solution**:

```python
class Solution:
    def deleteDuplicates(self, head: ListNode | None) -> ListNode | None:

        dummy = ListNode(0, head)
        prev = dummy
        curr = head

        while curr:

            if curr.next and curr.val == curr.next.val:

                duplicate = curr.val

                while curr and curr.val == duplicate:
                    curr = curr.next

                prev.next = curr

            else:
                prev = curr
                curr = curr.next

        return dummy.next
```



Time : O(n)

Space :O(1)

**Example 9**: [1721.Swapping Nodes in a Linked List](https://leetcode.com/problems/swapping-nodes-in-a-linked-list/)

You are given the `head` of a linked list, and an integer `k`.

Return *the head of the linked list after **swapping** the values of the* `kth` *node from the beginning and the* `kth` *node from the end (the list is **1-indexed**).*

**Solution**:

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def swapNodes(self, head: ListNode | None, k: int) -> ListNode | None:

        first = head
        second = head

        for _ in range(k - 1):
            first = first.next

        current = first

        while current.next:
            current = current.next
            second = second.next

        first.val, second.val = second.val, first.val

        return head
```

Time :O(n)

Space : O(1)