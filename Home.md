Determine whether an integer is a palindrome. An integer is a palindrome when it reads the same backward as forward.

确定整数是否是回文。当它向前读和向后读一样时，整数是回文。
Example 1:

<li>Input: 121 <li/>
Output: true

Example 2:

<li>Input: -121 <li/>
Output: false
Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.

算法:
```java
class Solution {
    public boolean isPalindrome(int x) {
//当整数为负数时，因为前面有负号，所以直接返回 false。当整数不为0且整数的最后一位为0时直接返回false。
    if (x<0 || (x!=0 && x%10==0)) return false;
    int rev = 0;
    while (x>rev){
//将整数的后半部分倒序。
    	rev = rev*10 + x%10; 
    	x = x/10;
    }
//x==rev是用于判断整数有偶数位:3113，x==rev/10用于判断整数有奇数位：11311
    return (x==rev || x==rev/10);
}

}
```