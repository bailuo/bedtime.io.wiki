1. 具有pending, fulfilled, rejected 三种状态
2. 可以满足then, catch 的链式调用功能
3. resolved的状态下有value值，在rejected下面，有reason

```js
 class MyPromise{
    constructor(fn) {
       super();
       this.state = 'pending';
       this.value = undefined;
       this.reason = undefined;
       this.onResolvedCallbacks = [];
       this.onRejectedCallbacks = [];
       const resolve = (value){
           if(this.state !== 'pending'){
              console.log('This promise is resolved or rejected, cannot be resolved again');
              return false;
           }
           this.state = 'fulfilled';
           // value 赋值
           this.value = value;
           // 如果有任何需要执行的callback，全部执行
           this.onResolvedCallbacks.forEach(f=>f(value));
       };
       const reject = (reason){
           if(this.state !== 'pending'){
               console.log('This promise is resolved or rejected, cannot be resolved again');
               return;
           }
           this.state = 'rejected';
           // 赋值reason 
           this.reason = reason;
           // 执行所有的callback
           this.onRejectedCallbacks.forEach(f => f(reason));
       };
       try{
          fn(resolve, reject);
       }catch(_err) {
          reject(_err);
       }
    }
    then(_onFulfilled, _onRejected){
         _onFulfilled = typeof _onFulfilled === 'function' ? _onFulfilled : value => value;
         _onRejected = typeof _onRejected === 'function' ? _onRejected : err => { throw err };
         let promise = new MyPromise((_resolve, _reject) => {
             if(this.state === 'fulfilled'){
                 // 同步，走下一个循环
                 setTimeout(() => {
                     try{
                         let v = _onFulfilled(this.value);
                         resolePromise(promise, v, _resolve, _reject);
                     }catch(_e){
                         _reject(_e);
                     }
                 }, 0);
             } else if(this.state === 'rejected') {
                // 同步，走下一个循环
                 setTimeout(() => {
                     try {
                         let r = _onRejected(this,reason);
                         resolvePromise(promise, r, _resolve, _reject);
                     }catch(_e){
                         _reject(_e);
                     }
                 }, 0);
             }
             else{ // pending
                // 异步, 把resolve放入callback的队列里面，state改变的时候，执行回调
                // 成功的队列
                this.onResolvedCallbacks.push(() => {
                    setTimeout(() => {
                        try{
                            let f = _onFulfilled(this.value);
                             resolvePromise(promise, f, _resolve, _reject);
                        }catch(_e) {
                            _reject(_e);
                        }
                    }, 0);
                });
             }
             // 失败的队列
             this.onRejectedCallbacks.push(() => {
                 setTimeout(() => {
                        try{
                            let f = _onRejected(this.reason);
                             resolvePromise(promise, f, _resolve, _reject);
                        }catch(_e) {
                            _reject(_e);
                        }
                }, 0);
             })
         });
         return promise;
    }
    // 这个方法基本完全照抄掘金的一个方案
    resolvePromise(promise, x, resolve, reject){
        // 禁止循环调用，这里算是一个优化吧
        if(x ==== promise) {
            return reject(new TypeError('Chaining cycle detected for promise'));
        }
        let called;
        // x不是null 且x是Object（Function）才执行方法，如果是一个值，则直接resolve了
        if(!x || (typeof x !== 'object' && typeof x !== 'function')){
            resolve(x);
        }
        try{
            let { then }  = x;
            if(typeof then === 'function'){
                then.call(x, y=> {
                    if(called) return;
                    called = true;
                    // resolve的结果依旧是promise 那就继续解析
                    resolvePromise(promise, y, resolve, reject); 
                }, err => {
                    // 成功和失败只能调用一个
                    if (called) return;
                    called = true;
                    reject(err);// 失败了就失败了
                })
            }
        }catch(e) {
            if(called) return;
            called = true;
            reject(e);
        }
    }
 }
```