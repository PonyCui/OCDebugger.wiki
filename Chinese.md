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

### Remote and Local Logging
OCDebugger makes logging much easier than you thing. You ```#import "OCDebugger.h"``` into prefix header file. That's enough. All NSLog() message will send to server and save in local.
And we eager to do more, we want to debug like ```lldb```, and we will finish it next version.

_**All logging is realtime transferring.**_

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/4.png)
![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/5.png)

### Debug Point
OCDebugger invent a way to debug faster, the Debug Point! We call it Point.
If you want to replace a variable while running an app, how can you do with that? Maybe you will setup an remote server, set a JSON mapping file? Maybe you will use local code to perform it?
Here is an example.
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
We add point into ```testPoint``` and ```testText``` method, and then, if we make Point valid, it will return the assigning value or object.
The difference of ```OCDValuePoint``` and ```OCDObjectPoint``` is, ```OCDValuePoint``` returns bool/int value, ```OCDObjectPoint``` returns NSObject.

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