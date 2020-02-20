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