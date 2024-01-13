# NFCommPlugin 构建服务器大厦的基础引擎
### NFKernelPlugin     核心引擎    其他引擎的基础，也是第一个加载的引擎
* NFCConfigModule
* NFCCoroutineModule
* NFCEventModule
* NFCKernelModule
* NFCLogModule
* NFCMessageModule
* NFConsuleModule
* NFCTaskModule
* NFCTimerModule
* NFMonitorModule
### NFNetPlugin        网络引擎    tcp/udp/http以及共享内存通讯实现，该引擎使用了网络通讯以及共享内存通讯的统一封装。然你只需要修改配置，就可以在网络通讯和共享内存通讯之间切换。
### NFDBPlugin         数据库引擎  实现了对mysql/redis的同步异步使用的封装
### NFXPlugin          脚本引擎    实现对lua/python脚本的封装