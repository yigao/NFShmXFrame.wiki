# 以Debug为例
## 首先配置好服务器
1. 找到Install/FishBusPlugin配置目录，有一系列lua配置文件， 打开Common.lua文件:

![FishBusPlugin](https://github.com/yigao/NFShmServer/assets/5827943/f5f19a03-00d4-476f-b35d-efefa83a6462)
2. 配置好外网IP：NF_EXTER_SERVER_IP(你的服务器的外网IP， 如果你不需要外网IP，填写内网IP或者127.0.0.1）

![` 4{}RC3YL1B%)LW9LX8A4W](https://github.com/yigao/NFShmServer/assets/5827943/fbce6c2d-a0b5-4c82-8b6c-80354495dc30)

3. 配置好数据库IP，RedisIp(可以不修改)

![(50E@KGX)(}{T(R3CSMSOZ2](https://github.com/yigao/NFShmServer/assets/5827943/56069de7-5d74-4502-a390-da5a53c46410)

4. 配置好plugin.lua, 如果你要使用AllServer模式(整个分布式服务器在一个进程里运行),确保AllServer里的配置没有问题:
 打开NFMasterServerPlugin, NFRouteServerPlugin, NFProxyServerPlugin, NFProxyClinetPlugin的注释
![7YV$ `)~T72G8QFXNE`RRIL](https://github.com/yigao/NFShmServer/assets/5827943/d68d92cd-76c6-4c9f-bf0e-4ad1ed54b419)


### Linux环境(Centos7)
1. cd Install/Bin/Dynamic_Debug 会看到编译出来的so文件，以及NFPluginLoader加载程序

![2O96HG6J@C% XN8 2DJ6W(B](https://github.com/yigao/NFShmServer/assets/5827943/3d24ad30-4c1d-4be0-a9ea-78371696b80a)

2. 执行CreateScript.sh脚本，会创建整个分布式服务器的执行脚本。

![RQK)3GYB1C1LJ1}9F7V9T39](https://github.com/yigao/NFShmServer/assets/5827943/4c9db900-e77b-473f-9327-eb9f390705b8)

3. 执行创建出来的Start.sh用来开启所有服务器, Stop.sh脚本用来关闭所有服务器，Alllog.sh用来查看所有服务器的日志

![MJ8Z9J`C%DE6F1FCM~L8UKW](https://github.com/yigao/NFShmServer/assets/5827943/0911b195-b533-41bc-a8b4-963a42fcff7f)

4. 除了使用CreateScript.sh来创建脚本分布式运行外，你也可以合并分布式服务器，分布式合一，整个分布式的主进程主线程合一，在一个进程里运行，方便调试，开发：
执行./NFPluginLoader --Server=AllServer --ID=1.13.1.1 --Config=../../Config/Fish --Plugin=../../FishBusPlugin --restart
如果有App Finish All Task, App Inited Success..............的输出，说明所有启动成功

![P(9$M( {G67XA}C2M$BXK V](https://github.com/yigao/NFShmServer/assets/5827943/34b7aea3-0e35-4fd0-aa23-f61bab23441c)

### Windows环境(vs2017以上版本)
 在Install/Bin/Debug目录下，有一个rund_allserver.bat脚本，点击启动即可