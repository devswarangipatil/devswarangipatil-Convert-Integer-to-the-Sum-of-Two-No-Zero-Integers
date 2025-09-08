# devswarangipatil-Convert-Integer-to-the-Sum-of-Two-No-Zero-Integers
No-Zero integer is a positive integer that does not contain any 0 in its decimal representation.  Given an integer n, return a list of two integers [a, b] where:  a and b are No-Zero integers. a + b = n The test cases are generated so that there is at least one valid solution. If there are many valid solutions, you can return any of them.


class Solution(object):
    def getNoZeroIntegers(self, n):
        def check(x):
            return '0' not in str(x)

        for i in range(1, n):
            j = n - i
            if check(i) and check(j):
                return [i, j]
                
