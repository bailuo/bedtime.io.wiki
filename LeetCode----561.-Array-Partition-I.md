Given an array of 2n integers, your task is to group these integers into n pairs of integer, say (a1, b1), (a2, b2), ..., (an, bn) which makes sum of min(ai, bi) for all i from 1 to n as large as possible.

### 代码
```js
/**
 * @param {number[]} nums
 * @return {number}
 */
var arrayPairSum = function(nums) {
    let result = 0;
    const sorted = nums.sort(function(a,b){
        return a - b;
   });

   for(let i = 0 ; i< nums.length; i += 2){
       result += sorted[i]
   }
    return result;
};
```
### 思路
从小到大先排列，这样就能保证有足够多的大数在取最小值的时候取到
