class Solution:
    def isPalindrome(self, x: int) -> bool:
        if x < 0:
            return False
        b = x
        s = 0
        while x != 0:
            a = x % 10
            x = x // 10
            s = s * 10 + a
        if s == b:
            return True
        else:
            return False
