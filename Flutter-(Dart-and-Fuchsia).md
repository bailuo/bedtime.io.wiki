### Flutter, Dart, and Fuchsia
Flutter和Dart,这两个东西往往都是放在一起说的，而Dart是Flutter的开发语言，前者是后者的依赖，因此想要了解Flutter，多少要了解一下Dart。不过，我们并不打算深入的将Dart展开描述，我们的目标是建立足够的基础，掌握足够的知识以方便我们开发Flutter应用。

P.S. 实际上Dart的存在并不只是单单为了Flutter服务。Dart这种语言也有着前后通吃，各端通吃的野心。在移动端，他因为Flutter而被人所知，在Web端则有DartWeb，在服务端有DartVm来和传统的服务端语言抢饭碗
#### Dart
##### 数据类型
1.numbers 
2.strings 
3.booleans 
4.lists  
5.maps 
6.runes  
7.symbols 
怎么样，前端的同学是不是觉得很亲切，很熟悉。其中lists可以理解为Array，而runes则提供了强大的UTF-32编码格式的表现形式。
##### Hello World
```js
void main() {
  print('Hello, World!');
}
```
通过上面的代码，我们的console就可以打印出Hello, World!了
```js
var names = ['Neo', 'Morpheus', 'Trinity'];
var meeting = {
    time : '10:20',
    date: '1999-01-01',
}
void main(){
    print('Hello,');
    names.forEach(print);
    print('I will see you on', meeting.date, meeting.time);
}
```
是不是更有几分熟悉的感觉了呢？实际上对于前端的同学来讲，完全可以轻松的从Javascript迁移到Dart上来，而且还会发现Dart对原来JS语言天生的弱类型这个弱点也有所弥补。个人感觉其同时具有Java的强类强结构性，又有JS脚本语言的异步等优势。

##### 线程模型
Dart和Js一样是单线程的语言。因为同步代码会造成线程阻塞，Dart推荐使用Future来实现异步编程。
关于Future， 官方的解释如下:
1. The function queues up work to be done and returns an uncompleted Future object.
2. Later, when a value is available, the Future object completes with that value (or with an error; we’ll discuss that later).
感觉上是不是很像ES6的Promise，实际上，不仅仅感觉上像，连写法都是一样的
```js
printDailyNewsDigest() {
  final future = gatherNewsReports();
  future.then((news) => print(news));
}
```
除了使用Future, Dart也允许我们使用async, await来做异步处理，比如
```js
printDailyNewsDigest() async {
  String news = await gatherNewsReports();
  print(news);
}
```

好了，关于Dart我们简单介绍到这里，想要了解更多关于Dart语言的知识，请参考官方网站https://www.dartlang.org

#### Flutter
进入Flutter的官方网站，在蓝色的GET STARTED按钮下方，是“Fast Development”, "Expressive and Flexible UI", 以及"Native Performance"。不难看出，这是Fluttert团队引以为豪的Flutter的三个特点。

给笔者的感觉，从开发体验上来讲，不论是从Java, Javascript, 还是Python迁移过来的开发者应该都不会觉得上手是一件比较难的事，尤其是对前端同学来说，迁移的成本可以说是非常低。不过对于开发者来讲，更重要的是其UI库够不够丰富，组件够不够多，如果造轮子成本有多大，还有其今后的应用广度，发展前景等等。

关于UI组件库这一块，Google已经准备了一些通用的组件，具体信息可以在https://flutter.io/widgets/ 上查看，开发者完全可以基于这些基本组件在上层封装自己的业务组件。

至于造轮子这一方面，除了上面说的可以基于基础组件封装上层组件外，也可以自己制作各种widget来满足开发的需要。而造轮子时，仅需要你能够掌握一定的Dart相关知识。

就目前而言，Flutter的发展速度喜人，而且其全栈通吃，多端可用的特性也让很多开发者对其有一定的信心。如果不想做先驱者，那么也不妨等待市场上基于Dart或者Flutter的类库更多一些再尝试加入这个阵营。

#### Fuchsia
明明是介绍Dart和Flutter,为什么又来了一个Fuchsia，因为这也是Flutter的应用场景之一。
Dart基础之上有Flutter，再上面有Fuchsia。
那么Fuchsia何许人也，引用百度百科上的解释:“Fuchsia，是由Google公司开发的继Android和Chrome OS之后的第三个系统”。根据Google的定义“Pink + Purple == Fuchsia (a new Operating System)”

采用Magenta内核，而非Linux。因为减少了厚重的中间层，相比Android资源消耗大幅降低，业内很多人对其的期望是在物联网上大展拳脚。而且目前已经有玩家在树莓派3(Raspberry Pi)上玩起了Fuchsia。

Fuchsia本身由C++, Python等多种语言编写，而Flutter作为UI层参与在其中

目前，关于这个操作系统的资料还相对比较少，更多资料请参考https://fuchsia.googlesource.com