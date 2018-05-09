
Navigation Timing的API给前端开发者，提供了对与前端静态资源加载性能的衡量能力。那么我们先了解以下其模型。

#### 时间点发生顺序
##### 离开上一个页面和重定向（不一定有）
1. navigationStart
2. rediretStart
3. unloadStart
4. unloadEnd
5. redirectEnd
##### 进入新页面
1. fetchStart (开始检查App cache)
2. domainLookupStart (开始DNS查找)
3. domainLookupEnd (结束DNS查找)
4. connectStart(TCP链接开始)
5. secureConnectionStart(SSL层)
6. connectEnd(TCP阶段结束)
7. requestStart（请求资源时间开始）
8. responseStart（获取服务器返回资源开始）
9. responseEnd (获取服务器返回资源结束)
10. domLoading (解析过程开始,dom可读状态为loading)
11. domInteractive (解析过程中，dom可读状态为interactive，此时dom对象中的所有节点已确定)
12. domContentLoadedEventStart( domContentLoadedEvent开始之前的时间点)
13. domContentLoadedEventEnd( domContentLoadedEvent完成的时间点)
14. domComplete(解析过程结束，dom可读状态为complete, processing部分结束)
15. loadEventStart（开始onload, 如果load事件没触发，返回0，否则返回时间）
16. loadEventEnd(当前文档加载完成)

#### 兼容方案
Navigation Timing虽然好，但是并不是所有的浏览器都能很好的支持，那么我们就需要一个兼容的方案，简单的说，就是取一个开始时间，然后在页面加载完成后或者你认为有意义的时间点来确定结束的时间点，从这里拿到差值。例如：
```html
<html>
<head>
<script type="text/javascript">
var start = new Date().getTime();
function onLoad() {
  var now = new Date().getTime();
  var latency = now - start;
  alert("page loading time: " + latency);
}
</script>
</head>
<body onload="onLoad()">
<!- Main page body goes from here. -->
</body>
</html>
```
那么我们这里提出一个问题，我们为了兼容不支持Navigation Timing API的浏览器，只能尽量贴近其时间去取，比如结束时间，我取的是onload事件中回调的时间。那么，这个回调时间大概是什么时候呢？

经过实验，结论是不一定，因为这取决于两个因素，一个是你设定时间的点在onload回调的哪一步，另外一个就是onload触发的时间。根据模拟IE9下，在浏览器中浏览某个页面所获得的数据，onload事件触发后立即取当前时间，比loadEventEnd时间要延迟24-30毫秒。这也就是说我们的精度差异在兼容方案中是难以保证的。


#### PerformanceNavigationTiming
虽然Navigation Timing Level 1 已经是REC的状态，但是其Level2文档更新于2018年2月，且目前是Draft状态。

在这个Draft文档中，最引人注目的是新加入的PerformanceNavigationTiming. PerformanceNavigationTiming对象中有一个 duration的字段，这个字段是我们上面提到的模型中loadEventEnd和startTime（一般都是0）的差值，通过duration，我们可以直接获得差值。


#### IE9的msPerformance API 模型

如果打开Can I Use, 我们可以看到Navigation Timing API支持在现代浏览器上都比较友好，其中包括IE9，但是经过研究后发现，IE系列的浏览器从IE9开始有一份和该草案思想很相似的另一条模型。

早在IE9的时代，微软就提供了这个window.msPerformance的API，里面包括navigation, timingMeasure, timing等子API，和W3C文档的内容不同，如果想得到整体的加载时间，我们可以直接使用timingMeasures或者通过loadEnd和fetchStart取差值来获取. 如果想要做IE9+的兼容，可以采用这个方案，如果是IE8或以下的话，则不能使用

```c
interface MSPerformanceTiming{
     readonly attribute unsigned longlong navigationStart;
     readonly attribute unsigned longlong fetchStart;
     readonly attribute unsigned longlong unloadStart;
     readonly attribute unsigned longlong unloadEnd;
     readonly attribute unsigned longlong domainLookupStart;
     readonly attribute unsigned longlong domainLookupEnd;
     readonly attribute unsigned longlong connectStart;
     readonly attribute unsigned longlong connectEnd;
     readonly attribute unsigned longlong requestStart;
     readonly attribute unsigned longlong requestEnd;
     readonly attribute unsigned longlong responseStart;
     readonly attribute unsigned longlong responseEnd;
     readonly attribute unsigned longlong domLoading;
     readonly attribute unsigned longlong domInteractive;
     readonly attribute unsigned longlong domContentLoaded;
     readonly attribute unsigned longlong domComplete;
     readonly attribute unsigned longlong loadStart;
     readonly attribute unsigned longlong loadEnd;
     readonly attribute unsigned longlong firstPaint;
     readonly attribute unsigned longlong fullyLoaded;
}

interface MSPerformanceNavigation{
     const unsigned short NAVIGATION = 0;
     const unsigned short RELOAD_BACK_FORWARD = 1;

     readonly attribute unsigned longlong type;
     readonly attribute unsigned longlong redirectedCount;
     readonly attribute unsigned longlong uniqueDomains;
     readonly attribute unsigned longlong requestCount;
     readonly attribute unsigned longlong startTime;
}
```
* 可以参考 https://blogs.msdn.microsoft.com/ie/2010/06/28/measuring-web-page-performance/
