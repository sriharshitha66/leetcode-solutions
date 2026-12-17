# 15. 3Sum
  
<br>**Problem:** https://leetcode.com/problems/3sum/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Two Pointers, Sorting<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-17 12:10 local time

**Runtime:** 1887 ms (beats 15.705900000000273%)
**Memory:** 20.1 MB (beats 7.2725999999999855%)


<!-- leetgit:submissionId=2218925625 codeHash=4c9afb53cfc2ebde4f370aa40ac696b92a630882ae744ef6bf7e559e3d909423 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def threeSum(self, nums):
        """
        :type nums: List[int]
        :rtype: List[List[int]]
        """
        result=set()
        nums.sort()
        for i in range(len(nums)):
            sum=nums[i]
            lp=i+1
            rp=len(nums)-1
            while(lp<rp):
                target=sum+nums[lp]+nums[rp]
                if target==0:
                    result.add((nums[i],nums[lp],nums[rp]))
                    lp+=1
                    rp-=1
                elif target<0:
                    lp+=1
                else:
                    rp-=1
        return [list(x) for x in result]

         
          

            

        
```
