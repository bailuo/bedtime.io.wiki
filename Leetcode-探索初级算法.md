从排序数组中删除重复元素并且返回修改后的数组
```js
/**
 * @param {number[]} nums
 * @return {number}
 */
var removeDuplicates = function(nums) {
    let repeatCount = 0;
    for(let i = 1; i < nums.length; i++) {
        if(nums[i] === nums[i -1]){
            repeatCount ++;
            continue;
        }
        nums[i - repeatCount] = nums[i]  
    }
    return nums.length - repeatCount
};
```

买卖股票的最佳时机 II
给定一个数组，它的第 i 个元素是一支给定股票第 i 天的价格。设计一个算法来计算你所能获取的最大利润。你可以尽可能地完成更多的交易（多次买卖一支股票）。注意：你不能同时参与多笔交易（你必须在再次购买前出售掉之前的股票）。
```js
/**
 * @param {number[]} prices
 * @return {number}
 */
var maxProfit = function(prices) {
    let total = 0;
    for(let i = 1 ; i < prices.length; i++) {
        if(prices[i] >= prices[i-1]){
           total += (prices[i] - prices[i-1])
        }
    }
    return total;
};
```

旋转数组
```js
给定一个数组，将数组中的元素向右移动 k 个位置，其中 k 是非负数。
输入: [1,2,3,4,5,6,7] 和 k = 3
输出: [5,6,7,1,2,3,4]
/**
 * @param {number[]} nums
 * @param {number} k
 * @return {void} Do not return anything, modify nums in-place instead.
 */
var rotate = function(nums, k) {
    
};
```