# 16. 3Sum Closest
  
<br>**Problem:** https://leetcode.com/problems/3sum-closest/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Two Pointers, Sorting<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-28 06:11 local time

**Runtime:** 445 ms (beats 81.40440000000002%)
**Memory:** 12.4 MB (beats 13.219899999999992%)


<!-- leetgit:submissionId=2226245988 codeHash=43b8c084978c6df34c73eb3f7df1aef62f76a518355ec7521a9774cc159e6033 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def threeSumClosest(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        nums.sort()
        
        n=len(nums)
        target_sum=nums[0]+nums[1]+nums[2]
        for x in range(n):

            i=x+1
            j=n-1
            while(i<j):
                curr_sum=nums[x]+nums[i]+nums[j]
                if abs(target-curr_sum) < abs(target-target_sum):
                    target_sum=curr_sum
                elif curr_sum<target:
                    i+=1
                elif curr_sum>target:
                    j-=1
                else:
                    return curr_sum
        return target_sum

        
```
