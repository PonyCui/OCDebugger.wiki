## OCDebugger Introduce

In the iOS development process, an easy to use, efficient debugging tools for developers, can play a multiplier effect. I've used a lot of network packet capture tools including Fiddler, Paros, Charles, PonyDebugger, these tools have their own advantages, but there are some drawbacks.

Fiddler is developed using C #, does not work on mac installation of iOS developers, tasteless chant;

Paros is developed using Java, I always do not like Paros interface, and install configuration Paros is not easy；

Charles is friendly for developer, but still needs proxy setting.

Personally, I just hope I develop applications that run in the proxy server, when you quit the application, I hope to return to the real environment. Said capture tools have a common drawback is the need to install a fake cert to capture HTTPS connections, along with the increasing number https server arrangement, configure it will be quite troublesome.

For this reason, I also began to refer PonyDebugger developed new debugging tools OCDebugger, why should develop this tool? I think PonyDebugger been too long not updated, the functionality and experience have been behind the claim, and PonyDebugger also requires developers to install their own server application and use Chrome developer tools, is cumbersome.

## OCDebugger functionalities
### Network tools
1. Supports SSL (non-proxy mode), without generating a fake certificate you can capture all http / https requests.
2. Restful interface debug support (future might support Protobuf, WUP debugging), can be directly formatted JSON.
3. Support retransmission network requests and network requests are executed in real machine again.
4. Support modifying the network request parameters (Header, URL, Body, Method), modified retransmittable network requests.
5. Support the modification (Mapping) network requests, while supporting network returns the results to modify (Rewrite).
6. Hosts binding（/etc/hosts.

### Debug tool
1. NSLog() remotely and locally.
2. Debug Point
3. Finder view delete and fix sandbox files.

## OCDebugger Installing
### Use CocoaPods
add ```pod 'OCDebugger'``` to Podfile ,and pod install
### Request appid and apptoken
Use any kinds of web browser [Dashboard](http://ocdebugger.sinaapp.com/dashboard/) at the top-right side of Dashboard click "Request AppID", just wait a moment, you will gain your appid and apptoken, copy it.
### Configure
after Pod install ，at AppDelegate ```applicaton:didFinishLaunchingWithOptions:``` block,paste below code
```
[OCDebugger setAppID:@"yourappid" appToken:@"yourapptoken"];
[OCDebugger setEnabled:YES];
```
### View data
at Dashboard, click top-right side Change AppID，input your appid and apptoken, and then run your app。

## Use OCDebugeer helps iOS developer
### Sniff iPhone network connections
#### Sniff
OCDebugger 默认就会将你所有的http/https请求数据发往服务器，你不需要进行其它代理设置。在Dashboard中，你可以看到类似下图的信息。

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/1.png)

1. Device ID 是你的设备ID，每台设备都拥有一个六位数的ID；
2. 表格的顶部输入框可以筛选出你想的结果。
3. 点按Clear可以清空所有结果

#### 查看结果
要查看具体的请求结果，点击对应的Host或者Path，弹出层中已经的Request、Response分别对应请求内容、响应内容，其中响应内容如果符合JSON格式则会自动转换成JSONEditor方便阅读。

#### 修改请求内容以及重发请求
有些时候为了调试服务器的接口，我们需要反复不同参数的网络请求。OCDebugger也可以方便地实现网络请求的修改和重发功能。

1. 要重新发送请求，进入对应请求的详细结果页，然后点击Resend按钮即可。
2. 要修改对应请求参数，直接在Request选项卡中修改对应参数，然后点击Resend即可。
3. 重新发送的请求会在结果列表中标红，方便开发者区分。

#### Mapping 功能
OCDebugger 的Mapping功能与Charles的Map功能保持一持，Mapping功能可以将指定的网络请求重定向到另一个网址。
在HTTP Connections标题的右侧，有一个 Modifier 入口，点击它。

然后点击“Create Mapping Rule”，即可看到如下对话框

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/9.png)

我们需要分别填写网络重定向的源地址和目的地址，对于不需要限制或者不需要修改的条件，留空就可以了。上图是一个示例，把所有www.google.com的请求重定向到www.github.com

#### Rewrite 功能
Rewrite 功能适合对符合条件的网络请求进行替换（目前只支持简单查找替换，只支持替换返回结果）。
你需要打开 Modifier 窗口，然后点选 Rewrite 选项卡，点击 "Create Rewrite Rule"，即可看到如下对话框

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/10.png)

上图的示例是，我们把www.github.com域名下的所有请求结果中的GitHub字样替换为Hacked。

#### 注意点

需要注意的是，Mapping和Rewrite功能是需要从服务器中获取数据后才能生效的，因此，在应用则启动的时候，会有短暂的不可用状态（后面版本会加入缓存机制）。

#### Hosts绑定

要在iOS真机中为某个域名指定IP地址并不容易，即使是越狱机器的设置也相当麻烦，使用OCDebugger，只需一句话即可完成hosts的绑定
```
[OCDebugger setHost:@"www.github.com" IPAddress:@"127.0.0.1"];
```

### 调试工具
#### 远程+本地NSLog()

Pony曾经使用过NSLog、DDLog，两者都不尽人意，当真机不使用USB连接到xcode时，想要看一下log都不容易。为此，OCDebugger集成了log保存、发送到服务器功能，这个功能是默认开启的。

要查看Log，只需要打开Dashboard，在Online Deivces中点选你要查看Log的机器就可以看到了。

你也可以在真机上查看Log，在任意界面，摇一摇你的iPhone，就会弹出actionSheet，选中Log按钮即可。

#### Point 指定代码返回点

Pony 会经常使用这个功能实现一件事情，那就是在真机中快速切换接口的“正式环境”和“测试环境”，像以下代码就是简单的做法
```
- (BOOL)isTestEnvironment {
    OCDValuePoint(@"测试环境", YES);
    return NO;
}
```

当需要切换环境的时候，摇一摇iPhone，选择Debug Point，就可以打开或者关闭测试环境了。当然了，Point的用途不限于此。

#### Finder

当开发者想查看应用沙箱内的文件时，最原始的方法是把手机连到Mac上，使用ifunbox等工具查看。

我们有没有更简捷的方法？ OCDebugger 默认就支持这个功能，使用Dashboard，在Online devices中选择需要操作的设备，选择Finder选项卡，输入你想要执行的shell命令即可。** 根目录是沙箱主目录 **

1. 使用ls浏览当前目录文件
2. 使用rm删除文件
3. 使用vi编辑文件
4. 使用cd切换目录

OCDebugger 只封装了一小部分有用的命令，希望你喜欢

## 终语

OCDebugger 只是Pony在工作时间以外的一个小作品，其中必然存在很多缺陷，欢迎各种提出issue指正，虽作出很大努力，但很多代码都未严格编写，难免阅读困难。

在应用上线前，务必将 OCDebugger 从 Podfile 文件中移除，并执行 pod update。

Pony 会继续开发OCDebugger，加入更多功能。

## 参考

1. 部分文字参考《iOS开发进阶》第3章 唐巧 著。