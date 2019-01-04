##### Question:
Given a binary tree, check whether it is a mirror of itself (ie, symmetric around its center).
##### 链接
https://leetcode.com/problems/symmetric-tree/
##### 我的解法：
这道题官方提供了两个思路，我想到的差不多是第一种，不过写的比较啰嗦，后来看了官方Java版本的代码，做了一些修改，同时也觉得自己的编码能力确实还需要好好提高一下，平时写代码的时候，要整理一下思路再动笔比较好。

这个解题思想的的重要的点就是抓住对称树的特征，那么就要求左边和右边是完全镜像的。那么除了最顶部的是一个特例，底下的要求完全镜像。我初始做的版本就是把顶部的抛除掉顶部的，然后计算底下的，结果为了做成迭代的花了很多时间在代码逻辑的处理上。后来看官方的方法，才想到，其实我当成两颗分离的镜像树，那么思路就清晰多了

下面是我的解法

```js
/**
 * Definition for a binary tree node.
 * function TreeNode(val) {
 *     this.val = val;
 *     this.left = this.right = null;
 * }
 */
/**
 * @param {TreeNode} root
 * @return {boolean}
 */
var isSymmetric = function(root) {
    if(!root){
        return false;
    }
    //  把原来左右分支分别拆成两棵树
    return symmetricCheckHelper(root, root);
};
const symmetricCheckHelper = function(nodeLeft, nodeRight) {
    // 当左边分支，右边分支都不存在时，是第一种对称情况
    if(!nodeLeft && !nodeRight){
        return true;
    // 当左边分支，右边分支中存在一个则不对称
    }else if(!nodeLeft || !nodeRight){ 
        return false;
    }
    // 当左右分支均存在时，需要他们的值相等，且左分支的右分支与右分支的左分支相对称，另外一边也是如此
    return (nodeLeft.val  === nodeRight.val) && symmetricCheckHelper(nodeLeft.right, nodeRight.left) && symmetricCheckHelper(nodeLeft.left, nodeRight.right);
}
```

##### 另一种思路
看了官方的解决方案后，发现另外一种方案是我最开始脑子里想过的，即制作一个linkedlist，然后将树的值按照每一层放入linkedlist，然后再检验里面的值的排列。不过我在思考这个解决方案时出了一个差错。我的思路是每一层做一个list，然后遍历完了之后再检查。但是官方的想法就聪明多了。list只需要一份，每次用的时候先把原来的内容清空，然后放入新的。

