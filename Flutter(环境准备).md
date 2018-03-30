### 写在前面
在移动端为用户提供尽量流畅的体验的同时，减少开发成本，稍微有些追求的公司和团队都会去尝试。使用JSBridge, 接入Weex，使用RN， 这些方案的实践已经有很大的量了。然而，就是在这种百花齐放的状态下Flutter又低调登场了。
虽然出现在大众视野中时间不长，但是github上Flutter本身已经了2K以上的Star以及10K以上的commit，Flutter跨平台的特性让其快速的在很多地方备受推崇。

笔者认为，Flutter能在短时间内获得这么多人的认可，不仅仅是其是Google推出的新的技术框架，更因为其跨端的特性，不管你是一个Web开发者，或者一个客户端开发者，都可以使用Flutter去满足您日常的业务开发。同时，也相信Flutter的生态圈也会快速的丰盈起来。


### 准备环境
Flutter的安装分为Windows,Linux, MacOS三种版本
#### Mac下安装
##### 系统要求
安装Flutter SDK，要求系统为MacOS (64-bit)，并且需要预留不少于700MB的空间，安装过程中，需要用到bash, mkdir, rm, git, curl, unzip, which等常用命令或者工具。
##### 环境安装
```js
// 把flutter克隆到本地
git clone -b beta https://github.com/flutter/flutter.git
```
在做完上一步之后，我们需要修改环境变量，如果只是短暂的在当前环境使用，可以直接添加
```js
export PATH=`pwd`/flutter/bin:$PATH
```
对于需要永久性修改环境变量的同学，请参照以下方案
1. 决定并且找到准备安装Flutter的路径（比如路径是[PATH_TO_FLUTTER_GIT_DIRECTORY]），打开(如没有，请创建) *$HOME/.bash_profile.* 具体路径请同学根据自己机器的环境做出相应的改变。
2. 添加这一行
```js
export PATH=[PATH_TO_FLUTTER_GIT_DIRECTORY]/flutter/bin:$PATH
```
3. 保存，退出，然后 source $HOME/.bash_profile
4. 现在我们验证一下路径是否是我们想要的w
```js
echo $PATH
```
在环境设定完成之后，我们可以看看Flutter SDK需要哪些依赖, 命令如下（第一次运行命令时会安装）
```js
flutter doctor
```
5. 安装IDE
理论上来讲，开发Flutter应用可以使用任意的IDE，但是官方推荐的是Andriod Studio或者IntelliJ来进行日常的开发 具体安装IDE的。IntelliJ的开发者可以安装dart以及flutter的相关插件来为开发提供方便。其中Dart插件可以提供代码分析和提示，而Flutter插件则可勇于运行，热加载，以及debug

6. 其他
为了开发iOS应用和Android应用的时候方便查看效果和测试，我们还需要额外的增添一些东西。对于iOS开发者，需要安装XCode，而Android的开发者则需要Android Studio。


#### Windows下安装
##### 系统要求
1. Windows 7 or later (64-bit)
2. 400 MB空间
3. Windows下的Git工具

##### 环境安装
1. 把flutter克隆到本地
```js
git clone -b beta https://github.com/flutter/flutter.git
```
2. 更新路径配置
打开控制面板(Control Panel) > 点击用户账户(User Accounts) > 更改环境变量(Change my environment variables)>在用户变量(User variables)下，找到路径(Path)>增加 flutter\bin; 如果路径变量不存在则创建一个，然后将flutter\bin设置为其值,重启Windows使配置生效。

当变量配置完成并且生效后，然后执行flutter doctor，剩余的后续步骤与Mac下安装相同,也需要安装Android Studio环境和虚拟机。