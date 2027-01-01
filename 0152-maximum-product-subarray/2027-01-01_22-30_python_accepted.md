# 152. Maximum Product Subarray
  
<br>**Problem:** https://leetcode.com/problems/maximum-product-subarray/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Dynamic Programming<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 22:30 local time

**Runtime:** 7 ms (beats 93.281%)
**Memory:** 13.2 MB (beats 17.102799999999995%)


<!-- leetgit:submissionId=2229652097 codeHash=de17eec3fbf0e39c698f6d50b49ee93d24fb062059f4107f45fb99cb8f7c8500 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def maxProduct(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        prefix=1
        suffix=1
        best=nums[0]
        n=len(nums)
        for i in range(n):
            if prefix==0:
                prefix=1
            if suffix==0:
                suffix=1
            prefix*=nums[i]
            suffix*=nums[n-i-1]
            best=max(best,prefix,suffix)
        return best
            
        
        
```
