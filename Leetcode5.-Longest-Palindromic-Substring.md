Question: Given a string s, find the longest palindromic substring in s. You may assume that the maximum length of s is 1000.

这是一道medium难度的题。leetcode提供了几种解题思路，下面的是我认为比较容易理解的一种。寻找一个字符串的最长回文，这个算法基于一个思想就是，如果有回文，那么左右字符必然是对称的，那么我们就从某个字符的中心向左右同时搜寻。每轮搜索到回文情况结束为止。
```js
/**
 * @param {string} s
 * @return {string}
 */
var longestPalindrome = function(s) {
    if(!s) {
        return '';
    }
    let start = 0; // 开始指针
    let end = 0; // 结尾指针
    for(let i = 0; i < s.length; i++){
        const len1 = expandAroundCenter(s, i, i);
        const len2 = expandAroundCenter(s, i, (i+ 1));
        const len = Math.max(len1, len2);
        if(len > end - start){
            start = Math.ceil(i - (len - 1) / 2);
            end = i + len / 2;
        }
    }
    return s.substring(start, end + 1);
};

// 从字符串的当前左边指针，右边指针向字符串的中心搜索，
// 如果左边字符和右边字符相同，则说明出现回文
const expandAroundCenter = function(str, left, right){
   while(left >= 0 && right < str.length && str[left] === str[right]){
       left -= 1;
       right += 1;
   }
    return right - left  - 1;
}
```