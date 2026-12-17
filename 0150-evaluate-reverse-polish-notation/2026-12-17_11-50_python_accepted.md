# 150. Evaluate Reverse Polish Notation
  
<br>**Problem:** https://leetcode.com/problems/evaluate-reverse-polish-notation/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Math, Stack<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-17 11:50 local time

**Runtime:** 6 ms (beats 91.8782%)
**Memory:** 13.5 MB (beats 72.80050000000001%)


<!-- leetgit:submissionId=2218908136 codeHash=7ccf451a400b00f42cb68c651cbc9aac13ea2a2137524d73df5ef46bf1ee2bb3 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def evalRPN(self, tokens):
        """
        :type tokens: List[str]
        :rtype: int
        """
        ops=["+","-","*","/"]
        stack=[]
        for char in tokens:
            if char not in ops:
                stack.append(int(char))
            else:
                b=stack.pop()
                a=stack.pop()
                if char=="+":
                    stack.append(a+b)
                elif char=="-":
                    stack.append(a-b)
                elif char=="*":
                    stack.append(a*b)
                elif char=="/":
                    result=abs(a)/abs(b)
                    if (a < 0) != (b < 0):
                        result = -result
                    stack.append(int(result))
        return stack[-1]
```
