# 添加新的module，开发程序
  * NFTutorialPlugin目录下，加新文件NFTutorialModule.h
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialModule.h
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialModule
//
// -------------------------------------------------------------------------

#pragma once

#include <NFComm/NFPluginModule/NFIDynamicModule.h>

class NFTutorialModule : public NFIDynamicModule
{
public:
    NFTutorialModule(NFIPluginManager* p);
    
    virtual ~NFTutorialModule();

    virtual bool Awake();

    virtual bool Init();

    virtual bool Execute();

    virtual bool Shut();

    virtual bool Finalize();

    /*
     * 动态热更dll/so之后，模块调用的函数
     * */
    virtual bool OnDynamicPlugin();

	/**
	 * \brief 
	 * \param nTimerID 定时器函数
	 * \return 
	 */
	virtual int OnTimer(uint32_t nTimerID) override;
private:
	uint32_t m_idCount;
};
```
  * NFTutorialPlugin目录下，加新文件NFTutorialModule.cpp
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialModule.cpp
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialModule
//
// -------------------------------------------------------------------------

#include "NFTutorialModule.h"

#define TUTORIAL_TIMER_ID 10

NFTutorialModule::NFTutorialModule(NFIPluginManager* p): NFIDynamicModule(p)
{
	m_idCount = 0;
}

NFTutorialModule::~NFTutorialModule()
{
}

bool NFTutorialModule::Awake()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "tutorial awake...........");
	/**
	 * 定一个10秒执行一次的定时器
	 */
	SetTimer(TUTORIAL_TIMER_ID, 10000);
	return NFIDynamicModule::Awake();
}

bool NFTutorialModule::Init()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "tutorial init...........");
	return NFIDynamicModule::Init();
}

bool NFTutorialModule::Execute()
{
	return NFIDynamicModule::Execute();
}

bool NFTutorialModule::Shut()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "tutorial shut...........");
	return NFIDynamicModule::Shut();
}

bool NFTutorialModule::Finalize()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "tutorial finalize...........");
	return NFIDynamicModule::Finalize();
}

bool NFTutorialModule::OnDynamicPlugin()
{
	NFLogError(NF_LOG_SYSTEMLOG, 0, "tutorial OnDynamicPlugin...........");
	return NFIDynamicModule::OnDynamicPlugin();
}

int NFTutorialModule::OnTimer(uint32_t nTimerID)
{
	if (nTimerID == TUTORIAL_TIMER_ID)
	{
		m_idCount++;
		NFLogError(NF_LOG_SYSTEMLOG, 0, "id count:{}.......", m_idCount);
		//NFLogError(NF_LOG_SYSTEMLOG, 0, "xxxxxxxxxxxxxxxxxxxxx");
	}
	return 0;
}

```
  * NFTutorialPlugin.cpp文件里注册这个module, 加入下面代码
```
#include "NFTutorialModule.h"
void NFTutorialPlugin::Install()
{
	REGISTER_MODULE(m_pObjPluginManager, NFTutorialModule, NFTutorialModule);
}

void NFTutorialPlugin::Uninstall()
{
	UNREGISTER_MODULE(m_pObjPluginManager, NFTutorialModule, NFTutorialModule);
}
```
  * 编译, 然后执行, 查看打印信息，除了awake, init的打印外，会有一个定时器，每10秒打印一段信息
![IT}C1{R ~XA7} %EY8XE4IC](https://github.com/yigao/NFShmServer/assets/5827943/7ab172d9-ec74-4fbc-b82e-16517c855e31)

  * 不要关闭服务器，去掉OnTimer里的代码注释，然后编译：
```
int NFTutorialModule::OnTimer(uint32_t nTimerID)
{
	if (nTimerID == TUTORIAL_TIMER_ID)
	{
		m_idCount++;
		NFLogError(NF_LOG_SYSTEMLOG, 0, "id count:{}.......", m_idCount);
		NFLogError(NF_LOG_SYSTEMLOG, 0, "xxxxxxxxxxxxxxxxxxxxx");
	}
	return 0;
}
```
  * 编译成功后，复制链贴--dynamic=NFTutorialPlugin, 在执行界面执行--dynamic=NFTutorialPlugin，然后点确定键, 就可以动态加载so，来热更代码：
![M$YNY_$CMP7$56HLHS5TEB9](https://github.com/yigao/NFShmServer/assets/5827943/2b5ff8c2-ce44-4132-b047-114a6517e430)


  * 这里的热更只是演示，玩玩看，其实是无法用来实际的服务器开发中的. 注意这里的idcount的计算被重置了，因为整个引擎被删除，后来又重新加载了