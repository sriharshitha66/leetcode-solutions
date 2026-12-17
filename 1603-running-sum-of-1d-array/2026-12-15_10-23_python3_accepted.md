# 1603. Running Sum of 1d Array
  
<br>**Problem:** https://leetcode.com/problems/running-sum-of-1d-array/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Prefix Sum<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 10:23 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.1 MB (beats 68.1584%)


<!-- leetgit:submissionId=2217338587 codeHash=f39c4f61bca91504411761d21d8916c7fb26aa0ad460987c3d97cb37a3fdc775 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def runningSum(self, nums: list[int]) -> list[int]:
        n=len(nums)
        prefix=[0]*n
        prefix[0]=nums[0]
        for i in range(1,n):
            prefix[i]=prefix[i-1]+nums[i]
        return prefix


        
```
