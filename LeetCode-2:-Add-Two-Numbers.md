You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

### Array版本

```js
var addTwoNumbers = function(l1, l2) {
    const maxLength = Math.max(l1.length, l2.length);
    let nextExtra = 0;
    let newArray = [];
    for(let i = 0 ; i <maxLength; i++ ) {
        l1[i] = (l1[i]) ? l1[i] : 0;
        l1[i] = (l2[i]) ? l2[i] : 0;
        const current = l1[i] + l2[i] + nextExtra;
        if(current >= 10){
            nextExtra = Math.floor(current / 10);
        }else{
            nextExtra = 0; 
        }
        newArray.push(current % 10);
    }
    return newArray;
};
```
### LinedNode版本
```js
/**
 * Definition for singly-linked list.
 * function ListNode(val) {
 *     this.val = val;
 *     this.next = null;
 * }
 */
/**
 * @param {ListNode} l1
 * @param {ListNode} l2
 * @return {ListNode}
 */
var addTwoNumbers = function(l1, l2) {
    let carry = 0; // 进位
     let nextNode = new ListNode(0);
    let head =  nextNode;
    while(l1 || l2 || carry){
        let currentNode = nextNode;
        let currentSum = carry;
        if(l1){
            currentSum += l1.val;
            l1 = l1.next;
        }
        if(l2) {
            currentSum += l2.val;
            l2 = l2.next;
        }
        carry = (currentSum >= 10 ) ? Math.floor(currentSum / 10) : 0;
        currentSum =  (currentSum >= 10 ) ? (currentSum % 10) : currentSum;
        currentNode.next = new ListNode(currentSum);
        nextNode = currentNode.next;
    }
    return head.next;
};
```

