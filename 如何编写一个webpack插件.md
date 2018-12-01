### 动手写一个 webpack plugin

#### Webpack 插件的作用及原理

所谓君欲善其事，必先利其器。在动手写之前，我们先来弄清几个重要的问题。

1. Webpack 插件是做什么的，有什么作用
2. 其是如何工作的
   概括的说，webpack 的插件是为了在 webpack 运行生命周期的某个特定的点来提供一些特别的功能。比如说在编译过程中提供一些额外的信息。一般来讲，如果需要 webpack 的插件可以接受一些参数选项。

为了在生命周期的某个特定的点来完成某个特定的动作，这需要一个触发机制。webpack 本身在其生命周期中提供了一些 hooks，也就是允许我们触发事件的点，具体的一共有 22 个 hooks，webpack 的文档中有对这些钩子的触发点以及是同步还是异步有着比较详细的说明，请参考<a target="_blank" href="https://webpack.js.org/api/compiler-hooks/#entryoption">Compiler Hooks</a>

#### How To

那么我们接下来就要看一下如何写一个 webpack 的插件了，OK, 了解了 webpack 插件是如何工作的，那么我们在写插件的一些基本原则就可以定下来了

1. 插件必须有一个 apply 方法
2. 这个插件会在 webpack 工作中那个点发生作用
3. 以及我们要写异步的还是要写同步的

我们先从最简单的来，我们想在afterPlugins这个阶段，来打印一个hello world，那么我们的插件就可以这样写
```js
class SamplePlugin {
    apply(compiler){
        compiler.hooks.afterPlugins.tap('helloworld', () => {
            console.log('hello world');
        });
    }
}
```

#### 更进一步，了解 Tapable

虽然我们在上面简单的介绍了 webpack 插件的工作方式，也写了一个简单的 Webpack 的插件。如果想深入了解 webpack 插件的运行机制的话，就会接触到 tapable 这个东西。由于官方关于Tapable的资料很少，所以，大家在学习的过程中难免需要去阅读一些源码。

书归正传。Tapable 提供的是一种钩子机制，通关引入 tapable，我们可以在某个地方定义钩子，并且在另外的地方定义钩子触发时所需要的回调方法。这是一种很好的事件管理机制，而且不仅仅可以用于 webpack。因为通过引入 Tapable 后，我们可以将事件处理的代码解耦。
比如说，我在书店页面上需要处理一个购买的 click 事件，传统的方法，我需要在 click 下面写一大堆的回调方法的代码

```js
class Books extends React.Component {
  // 生产购买按钮
  renderPurchaseBtn = () => {
    return (<span onClick="this.onBtnClick">点击</span>);
  };
  // 购买按钮事件
  onBtnClick() {
    // call ajax and handle complex logic
  }
  render() {
    return this.renderPurchaseBtn;
  }
}
```

试想，如果我们需要在夫级组件或者子级组件想触发相同的 click 操作，那么还需要很多其他代码来完成。不仅麻烦，而且耦合。使用 tapable 的思想的话，我们可以将定义触发和实际实现分离开来。

```js
class Book{
    constructor () {
        // 定义hook
        this.hooks = {
            purchase : new SyncHook(price);
        };
    }
    // 购买时允许触发钩子，发布
    purchase(price){
        // trigger purcahse hook
        this.hooks.purchase.call(price);
    }
}
// shopping-cart.js
class Cart {
    // 购买同时获得礼品
    buyAll(){
        const books = new Book();
        // 订阅purchase事件
        books.hooks.purchase.tap('BuyAndGetGift', price => {
            // TODO 1. call ajax 2. send gifs
        })
    }
}
```
如果阅读源码，你会发现，tap的过程实际就是订阅者模式的订阅过程，而，call的过程则是实际上触发的过程。
可以看出，Tapable的这种思想优势很明显。而且最重要的是，如果使用传统的方法当我们的代码需要定义自己的事件和生命周期时，传统的方法就更难满足我们。
如果我解释不到位的，也可以参考<a href="https://juejin.im/post/5abf33f16fb9a028e46ec352">这篇文章</a>

#### Reference:
1. Webpack Plugin 介绍 https://webpack.js.org/concepts/plugins/
2. Webpack Plugin 的 API https://webpack.js.org/api/plugins/
3. Tapable https://github.com/webpack/tapable
