bind
```js
const bind = (that) => {
 const _self = this;
 let args = Array.protoptype.slice(arguments, 1);
 return function () {
    return _self.apply(_self, that, args.concat(Array.prototype.slice.call(arguments)));
 };
}
```
deepClone
```js
function deepClone (src) {
  if(typeof src === 'number' || typeof src === 'string'){
    return src;
  }
  const srcType = src instanceof Array ? 'array' : 'map';
  const copyArray = (array) => {
    if(!array || !array.length){
      return;
    }
    array.forEach(item => {
      result.push(deepClone(item))
    })
  }
  const copyMap = (map) => {
    const _mapKeys = Object.keys(map);
    if (!_mapKeys.length) {
      return;
    }
    _mapKeys.forEach(_mapkey => {
      result[_mapkey] = deepClone(map[_mapkey]);
    });
  }

  const copyFunc = srcType === 'array' ? copyArray : copyMap;
  const result = srcType === 'array' ? [] : {};
  copyFunc(src);
  return result;
}
```
debounce 
```js
var simpleDebounce = (func, delay) => {
  let timer = null;
  return function () {
    const _self = this;
    const args = arguments;
    clearTimeout(timer);
    timer = setTimeout(function () {
      timer = null;
      func.apply(_self, args);
    }, delay);
  };
};
window.addEventListener('click', simpleDebounce(function () {
  console.log('Run');
}, 2000));
```
throttle
```js
var simpleThrottle = (func, wait) => {
  let isIdle = true;
  return function () {
    const _this = this;
    const args = arguments;
    if (!isIdle) {
      return;
    }
    func.apply(_this, args);
    isIdle = false;
    setTimeout(() => {
      isIdle = true;
    }, wait);
  };
};
window.addEventListener('click', simpleThrottle(function () {
  console.log('Run...');
}, 2000));
```
delay
```js
const delay = (wait) => {
  return new Promise(resolve => {
    setTimeout(function() {
      resolve();
    },wait);
  });
}
delay(1000).then(() => {
})
```