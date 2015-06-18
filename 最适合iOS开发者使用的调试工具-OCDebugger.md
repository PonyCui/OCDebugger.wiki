## OCDebugger 简介

在iOS的开发过程中，一个易用、高效的调试工具，对于开发者来说能起到事半功倍的效果。我曾经使用过很多网络抓包工具，包括Fiddler、Paros、Charles、PonyDebugger，这些工具都各有优点，但同时存在一些缺点。

Fiddler 是使用C#开发的，不能在mac上安装，对iOS开发者来说，就是鸡肋呗；

Paros 是使用Java开发的，我总是不太喜欢 Paros 的界面，而且，Paros的安装配置也不方便；

Charles 是唐巧在《iOS开发进阶》一书中着重简介的，对于iOS开发者来说，着实是一大利器，但是，仍然需要在iPhone上配置代理服务器。

就个人来说，我只希望我开发的应用运行在代理服务器中，一旦退出这个应用后，我希望回到真实的环境。上述抓包工具都有一个共同缺点就是HTTPS的抓包需要安装伪证书，随着https服务器的布置日渐增多，配置起来就会相当麻烦。

为此，我也就开始参照PonyDebugger开发了新的调试工具OCDebugger，为什么要开发这个工具？我觉得PonyDebugger已经太久没更新了，功能和体验已经跟不上要求了，而且PonyDebugger还要求开发者安装自己的服务端应用并使用Chrome的开发者工具，着实麻烦。

## OCDebugger 功能点
### 网络工具
1. 支持SSL（非代理方式），无需生成伪证书即可捕获所有http/https请求。
2. 支持Restful接口调试（未来可能会支持Protobuf、WUP调试），可以直接将JSON格式化。
3. 支持重发网络请求，并且网络请求是在真机中再次执行的。
4. 支持修改网络请求参数（Header、URL、Body、Method），修改后可重发网络请求。
5. 支持网络请求的修改（Mapping），同时支持网络返回结果的修改（Rewrite）。
6. 支持Hosts绑定功能（/etc/hosts）。

### 调试工具
1. NSLog() 的远程获取以及本地存储。
2. Point 指定代码返回点。
3. Finder 远程查看、删除、修改沙箱目录文件。

## OCDebugger 的安装和使用
### 使用CocoaPods安装
在Podfile中加入 ```pod 'OCDebugger'``` 然后 pod install 就可以了
### 申请 appid 和 apptoken
使用任意浏览器打开 [Dashboard](http://ocdebugger.sinaapp.com/dashboard/) 在Dashboard右上角找到 "Request AppID"，稍等一会就可以看到你的appid和apptoken了，把这串东西先复制下来，等下有用。
### 配置代码
在 Pod install 好后的工程中，在AppDelegate的 ```applicaton:didFinishLaunchingWithOptions:``` 代码块内，粘贴以下代码
```
[OCDebugger setAppID:@"yourappid" appToken:@"yourapptoken"];
[OCDebugger setEnabled:YES];
```
### 查看数据
在Dashboard中，右上角点击Change AppID，输入你的appid和apptoken就可以开始查看数据了，这个时候，你的应用就可以Run起来了。

## 使用 OCDebugeer 协助 iOS开发
### 截取iPhone上的网络封包
#### 嗅探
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