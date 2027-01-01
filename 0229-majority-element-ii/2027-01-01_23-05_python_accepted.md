# 229. Majority Element II
  
<br>**Problem:** https://leetcode.com/problems/majority-element-ii/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Hash Table, Sorting, Counting, Boyer–Moore Majority Vote Algorithm<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 23:05 local time

**Runtime:** 13 ms (beats 44.88069999999999%)
**Memory:** 18.3 MB (beats 5.329600000000009%)


<!-- leetgit:submissionId=2229684631 codeHash=7e08ecce8ad2ace249d0a3d48c11f422eda8a44d7d76e8ed411a9d815a34e9e5 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def majorityElement(self, nums):
        """
        :type nums: List[int]
        :rtype: List[int]
        """
        res=[]
        map={}
        n=len(nums)
        for num in nums:
            if num in map:
                map[num]+=1
            else:
                map[num]=1
        for key,value in map.items():
            if value>n/3:
                res.append(key)
        return res
        
```
