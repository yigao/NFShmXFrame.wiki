# 编译框架层
  注释掉最外面目录的CMakeLists.txt里的ADD_SUBDIRECTORY("game")和src目录下的CMakeLists.txt里的ADD_SUBDIRECTORY("NFServer"), 执行最外面的脚本./build_dynamic_debug.sh， 这样就只会编译框架层
  
![X1$@FVWY9P`ZJ~@IEJXQ~A4](https://github.com/yigao/NFShmServer/assets/5827943/01292c25-9649-4de1-b3fd-5f902599d13b)

![6 CAR RW3PYU6X{4D95TIM7](https://github.com/yigao/NFShmServer/assets/5827943/9595aeaf-7e3e-45b8-9a82-7f1a1b3f6e7a)

![6Y9 J~DWO0OS8BJ@TUJA0}0](https://github.com/yigao/NFShmServer/assets/5827943/2359f291-78d5-4f96-9846-5c60f1b1dae9)
  
## 编译文件在NFShmServer/Build/build64_debug,如果修改程序后，只要在这个目录下make，就会执行新的编译
## 编译后生成的文件在Install/Bin/Dynamic_Debug目录
![{`3LN25G{$@SNB{D $4Y1M5](https://github.com/yigao/NFShmServer/assets/5827943/a600c265-8770-4b6b-a0c8-c0ebdf5d74e2)


## 最简单的执行
  * cd Install/Bin/Dynamic_Debug  跳到目录Install/Bin/Dynamic_Debug
  * ./NFPluginLoader --Plugin=../../TutorialPlugin --Server=TutorialAllServer --ID=1.13.2.3 
    TutorialPlugin是lua引擎配置的目录，TutorialAllServer是引擎配置Plugin.lua里要加载的配置，如下图，本次只加载了NFKernelPlugin,也就是libNFKernelPlugin.so文件

![IU~)QET}M8I%IF05C}UG0ZJ](https://github.com/yigao/NFShmServer/assets/5827943/2275c5fe-79cc-4e18-8d52-99e6f5226ba6)

     服务器启动如下图:
![JQB)BCTNC8K (CY}~PZMO9A](https://github.com/yigao/NFShmServer/assets/5827943/c5ce10cb-5da0-4326-b229-e3761f583c08)

