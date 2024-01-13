# NFShmFrame的代码体系 #
架构采用分成架构，系统分为架构层,服务器框架层，具体的游戏业务层。具体的层次具体的目录，上层不会依赖下层，结构清晰。架构层,服务器层通用，不同的游戏分不同的目录.

![IUW6V5RXESUC0K5_G493 AV](https://github.com/yigao/NFShmServer/assets/5827943/a93f7927-2d7a-4bd4-97d7-6af7390ede18)

## NFShmFrame的代码目录
### NFrame 架构层代码 可以单独存在
* NFPluginLoader 服务器的插件加载引擎
* NFCommPlugin 构建服务器大厦的基础引擎
### NFServer 服务器框架层
### game 具体的游戏逻辑层
