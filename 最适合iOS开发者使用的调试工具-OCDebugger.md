#最适合iOS开发者使用的调试工具 OCDebugger

## OCDebugger 简介

在iOS的开发过程中，一个易用、高效的调试工具，对于开发者来说能起到事半功倍的效果。我曾经使用过很多网络抓包工具，包括Fiddler、Paros、Charles、PonyDebugger，这些工具都各有优点，但同时存在一些缺点。
Fiddler 是使用C#开发的，不能在mac上安装，对iOS开发者来说，就是鸡肋呗；

Paros 是使用Java开发的，我总是不太喜欢 Paros 的界面，而且，Paros的安装配置也不方便；

Charles 是唐巧在《iOS开发进阶》一书中着重简介的，对于iOS开发者来说，着实是一大利器，但是，仍然需要在iPhone上配置代理服务器。

就个人来说，我只希望我开发的应用运行在代理服务器中，一旦退出这个应用后，我希望回到真实的环境。上述抓包工具都有一个共同缺点就是HTTPS的抓包需要安装伪证书，随着https服务器的布置日渐增多，配置起来就会相当麻烦。

为此，我也就开始参照PonyDebugger开发了新的调试工具OCDebugger，为什么要开发这个工具？我觉得PonyDebugger已经太久没更新了，功能和体验已经跟不上要求了，而且PonyDebugger还要求开发者安装自己的服务端应用并使用Chrome的开发者工具，着实麻烦。