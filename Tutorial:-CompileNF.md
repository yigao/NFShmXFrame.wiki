# Linux(Centos7）编译服务器(更多详情参考[NFShmFrame编译.md](https://github.com/yigao/NFShmServer/blob/master/doc/NFShmFrame%E7%BC%96%E8%AF%91.md)):
## linux centos 安装可能需要的环境
 yum install git(用来下载源码git clone https://github.com/yigao/NFShmServer --depth=1)

 yum install gcc-c++

 yum install cmake

 yum install krb5-devel.x86_64
## Supported Compilers
GCC >= 4.8.5 (Tested on Centos 7默认即可)
## Build and Install
### 编译debug版本
 Run _**build_dynamic_debug.sh**_ to build Debug of NFShmServer

 编译后的可执行文件在Install/Bin/Dynamic_Debug目录下
### 编译release版本
 Run _**build_dynamic_release.sh**_ to build Release of NFShmServer

 编译后的可执行文件在Install/Bin/Dynamic_Release目录下

如果你的环境不是centos7, 而是别的系统，可以参考[NFShmFrame编译.md](https://github.com/yigao/NFShmServer/blob/master/doc/NFShmFrame%E7%BC%96%E8%AF%91.md)

# windows(vs2017上版本)编译服务器:
