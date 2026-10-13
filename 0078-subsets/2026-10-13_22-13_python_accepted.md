# 78. Subsets
  
<br>**Problem:** https://leetcode.com/problems/subsets/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Backtracking, Bit Manipulation<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-10-13 22:13 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.5 MB (beats 58.01%)


<!-- leetgit:submissionId=2171389071 codeHash=b2077d6d3853cd84ed99fb2ee45247c539c143a8d1b096c9db4281802c3b9879 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def subsets(self, nums):
        """
        :type nums: List[int]
        :rtype: List[List[int]]
        """
        ans=[]
        def seq(i,lists):
            if i>=len(nums):
                ans.append(list(lists))
                return
            lists.append(nums[i])
            seq(i+1,lists)
            lists.remove(nums[i])
            seq(i+1,lists)
        seq(0,[])
        return ans
        
```
