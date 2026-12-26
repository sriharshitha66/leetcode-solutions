# 326. Power of Three
  
<br>**Problem:** https://leetcode.com/problems/power-of-three/<br>

**Difficulty:** Easy<br>
**Topics:** Math, Recursion<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-26 23:00 local time

**Runtime:** 28 ms (beats 29.892799999999973%)
**Memory:** 12.1 MB (beats 43.09620000000002%)


<!-- leetgit:submissionId=2225355900 codeHash=c3e69ece66d38b690515f5ea56634fca02e21c304ae605dd4f5332b2d11f6670 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def isPowerOfThree(self, n):
        """
        :type n: int
        :rtype: bool
        """

       

        if n<=0:
            return False
        if n==1:
            return True
        while n%3==0:
            n//=3
                
        return n==1

        
```
