# 560. Subarray Sum Equals K
  
<br>**Problem:** https://leetcode.com/problems/subarray-sum-equals-k/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Hash Table, Prefix Sum<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-16 11:40 local time

**Runtime:** 47 ms (beats 22.11690000000002%)
**Memory:** 14.7 MB (beats 36.467%)


<!-- leetgit:submissionId=2218151141 codeHash=21f53bb6155455a0383fbf9d1e12d82593bda2fa20c8aac5e445a86f1626eee1 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def subarraySum(self, nums, k):
        """
        :type nums: List[int]
        :type k: int
        :rtype: int
        """
        count=0
        prefix=0
        map={0:1}
        
        for num in nums:
            prefix+=num
            count+=map.get(prefix-k,0)
            map[prefix]=map.get(prefix,0)+1
        return count
```
