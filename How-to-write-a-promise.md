最简单版本的promise，处理了pending， reject， fufilled三种状态
```js
class MyPromise {
    constructor(exector) {
        this.state = 'pending';
        this.value = undefined;
        this.reason = undefined;
        let resolve = value => {
            this.state = (this.state === 'pending') ? 'fulfilled' : this.state;
            this.value = value;
        };
        let reject = reason => {
            this.state = (this.state === 'pending') ? 'rejected' : this.state;
            this.reason = reason;
        };
        try {
            exector(resolve, reject);
        }catch(err) {
            reject(err);
        }
    }
}
```
但是，我们要考虑链式调用，所以还要实现一个then
```js
class MyPromise {
    constructor(exector) {
        // 代码同上
    }
    then(onFulfill, onRejectet){
        // 状态为fulfilled，执行onFulfilled，传入成功的值
    if (this.state === 'fulfilled') {
        onFulfilled(this.value);
      };
      // 状态为rejected，执行onRejected，传入失败的原因
      if (this.state === 'rejected') {
        onRejected(this.reason);
      };
    }
}
```
嗯，貌似没什么问题，但是如果使用起来，会发现为什么只有一个then生效了？所以我们的工作还没有做完.接下来的思路是，我们把promise初始化时，把后面一系列的callbacks存储起来，这样的话，我们每次then或者reject拿出一个来用
```js
 class MyPromise{
   // TODO
 }
```