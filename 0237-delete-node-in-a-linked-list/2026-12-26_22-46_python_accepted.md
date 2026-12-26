# 237. Delete Node in a Linked List
  
<br>**Problem:** https://leetcode.com/problems/delete-node-in-a-linked-list/<br>

**Difficulty:** Medium<br>
**Topics:** Linked List<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-26 22:46 local time

**Runtime:** 26 ms (beats 44.83590000000001%)
**Memory:** 12.7 MB (beats 76.5412%)


<!-- leetgit:submissionId=2225346123 codeHash=bcf1e1860073cbfe1e4051adf09d4bb99eaf08c9ad38679a8386203594fc3e69 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
# Definition for singly-linked list.
# class ListNode(object):
#     def __init__(self, x):
#         self.val = x
#         self.next = None

class Solution(object):
    def deleteNode(self, node):
        """
        :type node: ListNode
        :rtype: void Do not return anything, modify node in-place instead.
        """
        node.val=node.next.val
        node.next=node.next.next
        
```
