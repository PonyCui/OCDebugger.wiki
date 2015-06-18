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
#### Sniffer
OCDebugger default will be all you http / https requests data to the server, you do not need other proxy settings. In the Dashboard, you can see something like the following information.

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/1.png)

1. Device ID is your device ID, each device has a six-digit ID;
2. The table at the top of the input box to filter out results you want.
3. Tap Clear to empty all results

#### View Results
To see the specific results of the request, click on the corresponding Host or Path, pop-up layer has the Request, Response corresponding to the requested content, in response to the content, which respond to the contents if they meet the JSON format will be automatically converted into JSONEditor easy reading.

#### Modification request content and the retransmission request
Sometimes in order to debug the server's interface, we need to repeatedly request different network parameters. OCDebugger can be easily implemented modifications and retransmission function network requests.

1. To re-send the request to enter the corresponding request detailed results page, then click the Resend button.
2. To modify the corresponding request parameters, modify the corresponding parameter directly in the Request tab, and then click Resend can.
3. resend request will be successful red in the results list, enabling developers to easily distinguished.

#### Mapping Function
Mapping functions OCDebugger with Charles's Map feature to keep a hold, Mapping feature allows you to specify a network request is redirected to another URL.
HTTP Connections heading in the right side, there is a Modifier entry, click on it.

Then click "Create Mapping Rule", you can see the following dialog

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/9.png)

We need to fill in each source and destination addresses of network redirection that do not need or do not need to modify the conditions of restrictions, empty it. The figure is an example, to redirect all requests to www.google.com www.github.com

#### Rewrite function
Rewrite functions are suitable to meet the requirements of network requests to be replaced (currently only supports simple search and replace, which only supports alternate return results).
You need to open the Modifier window, then click Rewrite tab, click on the "Create Rewrite Rule", you can see the following dialog

![](https://raw.githubusercontent.com/PonyCui/OCDebugger/master/README_Resources/10.png)

The figure is an example, we have the word of all requests result www.github.com under the domain name of GitHub replaced Hacked.

#### Attention

Note that, Mapping and Rewrite function after need to get data from the server to take effect, therefore, the application is started, there will be a brief unusable state (later versions will join the caching mechanism).

#### Hosts

To iOS real machine Specify the IP address for a domain name is not easy, even if the machine is jailbreak, use OCDebugger, just a word to complete the hosts bind.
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