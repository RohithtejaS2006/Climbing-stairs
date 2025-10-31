# Climbing-stairs
class Solution(object):     def climbStairs(self, n):          # Base cases         if n &lt;= 2:             return n          # Dynamic Programming (Fibonacci pattern)         first, second = 1, 2         for i in range(3, n + 1):             third = first + second             first = second             second = third          return second
