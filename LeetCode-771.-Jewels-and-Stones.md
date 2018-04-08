https://leetcode.com/problems/jewels-and-stones/description/

You're given strings J representing the types of stones that are jewels, and S representing the stones you have.  Each character in S is a type of stone you have.  You want to know how many of the stones you have are also jewels.
The letters in J are guaranteed distinct, and all characters in J and S are letters. Letters are case sensitive, so "a" is considered a different type of stone from "A".

Example 1:
```js
Input: J = "aA", S = "aAAbbbb"
Output: 3
```


```js 
/**
 * @param {string} J
 * @param {string} S
 * @return {number}
 */
var numJewelsInStones = function(J, S) {
    const obj = {};
    let total = 0;
    for(let index = 0 ; index < J.length; index ++){
        if(!obj[J[index]]){
            obj[J[index]] = 0;
        }
    }
    for(let count = 0; count < S.length; count ++){
        if(obj.hasOwnProperty(S[count])){
            total += 1;
        }
    }
    return total;
};
```