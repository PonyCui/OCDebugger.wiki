# OCDebugger
OCDebugger 是一个非常易用的应用开发调试工具， 你可以使用浏览器或者iPhone本身去调试你开发的应用。这只是一个客户端库，我们也同时开源了Web应用的库（OCDServer），OCDServer会接收所有从iOS客户端发送的数据。你可以将OCDServer安装到自己的服务器上，当然，我也提供了一个公共的OCDServer服务器，请放心使用，这个服务器足够稳定。


和**PonyDebugger**不同的是，OCDebugger并不要求开发者使用谷歌浏览器开发者工具去调试应用，你只需要使用Safari、Chrome、Firefox甚至IE都可以。

OCDebugger 使用MIT开源协议.

## 功能

### 远程和本机调试面板

要查看调试数据，你可以在任何时候摇一摇你的手机，或者打开Web应用 (http://xxxx.com)

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/0.png)

### HTTP连接监听器

OCDebugger 使用 NSURLProtocol 方法嗅探所有网络连接。你只需要打开浏览器，静候网络连接信息到来。

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/1.png)

由于OCDebugger使用的是Foundation Framework提供的方法嗅探网络，这就意味着所有的http/https连接都可以被感知到。
所有流行网络封装库都可以被嗅探到，包括AFNetwoking/SDWebImage。
但是，如果网络库是使用更底层的CFNetwork或者C++封装的话，OCDebugger连接监听是不会有任何作用的。

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/2.png)
![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/3.png)

OCDebugger 会将小于32K的数据发送到服务器， Web应用会尝试将内容转换成美化的JSON样式。请求、回应的头部也会被捕获到。

### 远程和本地 Log
OCDebugger 使得 log 变得更轻松简单。 你只需要接照正常的安装步骤就可以启用OCDLog，所有的NSLog()都会转发到服务器和本地，而同时NSLog的日志也会同时出现在控制台。
TODO:我们希望做得更完美，我们希望能远程地进行类似lldb一样的调试。

_**所有的log都是实时传输的。**_

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/4.png)
![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/5.png)

### 调试点
OCDebugger 发现了一种更快捷的调试方法，调试点！
试想，在程序运行的过程中，如果你想替换某个变量，你会怎么做呢？你会在服务器上面建一个JSON文件？你会在本地用复杂的代码实现？
以下是我们的方法。
```
- (BOOL)testPoint {
    OCDValuePoint(@"test", YES);
    return NO;
}

- (NSString *)testText {
    OCDObjectPoint(@"How", @"How?");
    return @"What?";
}
```
我们添加了各一个调试点到```testPoint```和```testText```，如果我们将这些调试点设为“生效”，那么它就会提前地返回我们指定的值或者对象。
```OCDValuePoint```和```OCDObjectPoint```的不同之处在于, ```OCDValuePoint``` 返回 bool/int 值, ```OCDObjectPoint``` 返回对象.

We use local or remote control make Point valid or invalid.
![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/6.png)
![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/7.png)

### More 
We eager to develop more function to every developer. Please star OCDebugger, keep eyes with me. Thanks.

##Installation

###Technical
* Requeires iOS 6.0 or above (but I didn't test under iOS6)
* Xcode 6.3

###Installing
####CocoaPods
[CocoaPods](http://cocoapods.org/) automates 3rd party dependencies in
Objective-C.

Install the ruby gem.

    $ sudo gem install cocoapods
    $ pod setup

> Depending on your Ruby installation, you may not have to run as sudo to
> install the cocoapods gem.

Create a Podfile. You must be running on iOS 6 or above.

    platform :ios, '6.0'
    pod 'OCDebugger'

If you would like to use the latest version of PonyDebugger, point to the Github
repository directly.

    pod 'OCDebugger', :git => 'https://github.com/PonyCui/OCDebugger.git'

Install dependencies.

    $ pod install

When using CocoaPods, you must open the `.xcworkspace` file instead of the
project file when building your project.

####Manual
No recommend use manual installing.

##Usage

Copy ```OCDPrefixHeader.h``` to your project manually, it should not depend of Pods directory.

import ```OCDebugger.h``` and ```OCDPrefixHeader.h``` to your project prefix header file.

Go to web application http://xxxx.com , request an appid.

Type following code in any where you want.(Recommend applicaton:didFinishLaunchingWithOptions:)
```
[OCDebugger setAppID:@"yourappid" appToken:@"yourapptoken"];
[OCDebugger setEnabled:YES];
```

Enjoy now.

## Caution

Before you release your application, you must remove ```OCDebugger```, and ```pod update```.
OCDebugger is not a production environment library.