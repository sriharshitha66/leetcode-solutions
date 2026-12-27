# 151. Reverse Words in a String
  
<br>**Problem:** https://leetcode.com/problems/reverse-words-in-a-string/<br>

**Difficulty:** Medium<br>
**Topics:** Two Pointers, String<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-27 13:27 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.3 MB (beats 67.6172%)


<!-- leetgit:submissionId=2225770114 codeHash=d878c3d3954cfd1d798747fee59aa9f82af4c8117fedf78cc8aef4b1b73b7961 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverseWords(self, s):
        """
        :type s: str
        :rtype: str
        """
        return " ".join(s.split()[::-1])


            
        
        
```
