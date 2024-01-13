# 添加共享内存类，开发功能，实现热更
  * 添加头文件NFTutorialShmObj.h
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialShmObj.h
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialShmObj
//
// -------------------------------------------------------------------------

#pragma once


#include "NFComm/NFCore/NFPlatform.h"
#include "NFComm/NFShmCore/NFShmObj.h"

class NFTutorialShmObj : public NFShmObjTemplate<NFTutorialShmObj, 100, NFShmObj>
{
public:
    NFTutorialShmObj();
    
    virtual ~NFTutorialShmObj();
    
    int CreateInit();
    int ResumeInit();

    virtual int OnTimer(int timeId, int callcount);
private:
    uint32_t m_idCount;
    int m_timerId;
};
```
  * 添加文件NFTutorialShmObj.cpp:
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialShmObj.cpp
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialShmObj
//
// -------------------------------------------------------------------------

#include "NFTutorialShmObj.h"

NFTutorialShmObj::NFTutorialShmObj()
{
	if (EN_OBJ_MODE_INIT == NFShmMgr::Instance()->GetCreateMode())
	{
		CreateInit();
	}
	else
	{
		ResumeInit();
	}
}

NFTutorialShmObj::~NFTutorialShmObj()
{
}

int NFTutorialShmObj::CreateInit()
{
	m_idCount = 0;
	//10秒执行一次定时器
	m_timerId = SetTimer(10000, 0, 0, 0, 0, 0);
	NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateInit, m_idCount:{} m_timerId:{}", m_idCount, m_timerId);
	return 0;
}

int NFTutorialShmObj::ResumeInit()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "ResumeInit, m_idCount:{} m_timerId:{}", m_idCount, m_timerId);
	return 0;
}

int NFTutorialShmObj::OnTimer(int timeId, int callcount)
{
	if (timeId == m_timerId)
	{
		m_idCount++;
		NFLogError(NF_LOG_SYSTEMLOG, 0, "OnTimer, m_idCount:{} m_timerId:{}", m_idCount, m_timerId);
	}
	return 0;
}

```
  * 在NFTutorialPlugin.cpp加代码, 被共享内存类注册到共享内存系统中，这里注册的是一个单机类，会在系统刚启动的时候自动创建出对象
 ```
bool NFTutorialPlugin::InitShmObjectRegister()
{
	REGISTER_SINGLETON_SHM_OBJ(NFTutorialShmObj);//
	return true;
}
```
  * 在Plugin.lua文件里加入共享内存引擎
```
require "Common"

LoadPlugin =
{
	TutorialAllServer = {
		ServerPlugins = {
			-------------------------
			-----基础框架引擎-------------
			"NFKernelPlugin",
			"NFTutorialPlugin",
			"NFShmPlugin",
		};
		ServerType = NF_ST_NONE;
	},
}

```
  * 编译后，首先执行./shm_rm.sh, 这个脚本会删除以前的共享内存, 然后执行程序./NFPluginLoader --Plugin=../../TutorialPlugin --Server=TutorialAllServer --ID=1.13.2.3

![`@37CKQHH$3W _93~XKNNT1](https://github.com/yigao/NFShmServer/assets/5827943/7b83ad3b-73a6-4ade-b02c-bbc1729a0eb0)
    会发现程序执行了NFTutorialShmObj的CreateInit, 然后执行了定时器
  * Ctrl+C杀掉程序， 修改代码(只要不修改共享内存类的数据结构)，编译成功后,重新执行./NFPluginLoader --Plugin=../../TutorialPlugin --Server=TutorialAllServer --ID=1.13.2.3
![PZVXT@2{C6%R$A`NFPZV 22](https://github.com/yigao/NFShmServer/assets/5827943/070abd02-658d-49a5-8e26-c7596917ea86)

   会发现程序执行了NFTutorialShmObj都ResumeInit，并且共享内存的变量m_timerId和m_idCount都没有改变，依然是杀掉程序前的内容。而非共享内存的变量又重新开始了。这个就是共享内存热更的原理
  * 如果你这时候使用--dynamic=NFTutorialPlugin来更新引擎，就更有趣了..............我试了下，然而并没有屌用，共享内存的代码没有更新。可以看出使用动态加载dll/so的方法来热更其实是一件危险的事。玩玩还可以，真用来更新程序，估计得完蛋。