## 添加新的引擎代码
  * 在src/NFTest目录下创建NFTutorialPlugin, 并在NFTest/CMakeLists.txt里添加ADD_SUBDIRECTORY("NFNFTutorialPlugin")
```
CMAKE_MINIMUM_REQUIRED(VERSION 2.8)

ADD_SUBDIRECTORY("NFTestPlugin")
ADD_SUBDIRECTORY("NFTutorialPlugin")
```

  * NFTutorialPlugin目录下，添加CMakeLists.txt文件
```CMAKE_MINIMUM_REQUIRED(VERSION 2.8)
PROJECT(NFTutorialPlugin)

AUX_SOURCE_DIRECTORY(./ SRC)

if (CMAKE_BUILD_TYPE STREQUAL "Release")
	SET(LIBRARY_OUTPUT_PATH "${CMAKE_SOURCE_DIR}/Build/Lib/Release")
	ADD_LIBRARY( ${PROJECT_NAME} STATIC ${SRC} )
elseif(CMAKE_BUILD_TYPE STREQUAL "Debug")
	SET(LIBRARY_OUTPUT_PATH "${CMAKE_SOURCE_DIR}/Build/Lib/Debug")
	ADD_LIBRARY( ${PROJECT_NAME} STATIC ${SRC} )
elseif (CMAKE_BUILD_TYPE STREQUAL "DynamicRelease")
	SET(LIBRARY_OUTPUT_PATH "${CMAKE_SOURCE_DIR}/Install/Bin/Dynamic_Release")
	ADD_LIBRARY( ${PROJECT_NAME} SHARED ${SRC} )
	TARGET_LINK_LIBRARIES(${PROJECT_NAME})
elseif(CMAKE_BUILD_TYPE STREQUAL "DynamicDebug")
	SET(LIBRARY_OUTPUT_PATH "${CMAKE_SOURCE_DIR}/Install/Bin/Dynamic_Debug")
	ADD_LIBRARY( ${PROJECT_NAME} SHARED ${SRC} )
	TARGET_LINK_LIBRARIES(${PROJECT_NAME})
endif()
```
  * NFTutorialPlugin目录下，添加NFTutorialPlugin.h文件
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialPlugin.h
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialPlugin
//
// -------------------------------------------------------------------------

#pragma once

#include "NFComm/NFPluginModule/NFIPlugin.h"
#include "NFComm/NFPluginModule/NFIPluginManager.h"

//////////////////////////////////////////////////////////////////////////
class NFTutorialPlugin : public NFIPlugin
{
public:
    explicit NFTutorialPlugin(NFIPluginManager* p):NFIPlugin(p)
    {

    }

    virtual int GetPluginVersion();

    virtual std::string GetPluginName();

    virtual void Install();

    virtual void Uninstall();

    virtual bool InitShmObjectRegister() override;
};
```
  * NFTutorialPlugin目录下，添加NFTutorialPlugin.cpp文件
```
// -------------------------------------------------------------------------
//    @FileName         :    NFTutorialPlugin.cpp
//    @Author           :    gaoyi
//    @Date             :    24-1-13
//    @Email			:    445267987@qq.com
//    @Module           :    NFTutorialPlugin
//
// -------------------------------------------------------------------------

#include "NFTutorialPlugin.h"


#ifdef NF_DYNAMIC_PLUGIN

NF_EXPORT void DllStartPlugin(NFIPluginManager* pm)
{
	CREATE_PLUGIN(pm, NFTutorialPlugin)
};

NF_EXPORT void DllStopPlugin(NFIPluginManager* pm)
{
	DESTROY_PLUGIN(pm, NFTutorialPlugin)
};

#endif

//////////////////////////////////////////////////////////////////////////

int NFTutorialPlugin::GetPluginVersion()
{
	return 0;
}

std::string NFTutorialPlugin::GetPluginName()
{
	return GET_CLASS_NAME(NFTutorialPlugin);
}

void NFTutorialPlugin::Install()
{
}

void NFTutorialPlugin::Uninstall()
{
}

bool NFTutorialPlugin::InitShmObjectRegister()
{
	return true;
}

```
  * 执行新的编译，编译成功后会新加一个so文件。 找到TutorialPlugin下的Plugin.lua文件，添加"NFTutorialPlugin"
```
require "Common"

LoadPlugin =
{
	TutorialAllServer = {
		ServerPlugins = {
			-------------------------
			-----基础框架引擎-------------
			"NFKernelPlugin",
		};
		ServerType = NF_ST_NONE;
	},
}
```
  * 重新执行./NFPluginLoader --Plugin=../../TutorialPlugin --Server=TutorialAllServer --ID=1.13.2.3
    会有LoadPlugin:libNFTutorialPlugin.so的打印，说明加载成功
```
[INFO | 2024-01-13 14:59:25.638] | [NFCPluginManager.cpp:180:LoadAllPlugin] | [PluginLog:0] | NFPluginManager Awake................
[WARNING | 2024-01-13 14:59:25.638] | [NFCPluginManager.cpp:181:LoadAllPlugin] | [SystemLog:0] | LoadPlugin:NFKernelPlugin
[WARNING | 2024-01-13 14:59:25.638] | [NFCDynLib.cpp:40:Load] | [SystemLog:0] | LoadPlugin:libNFTutorialPlugin.so
[INFO | 2024-01-13 14:59:25.639] | [NFConsoleModule.cpp:94:CreateBackThread] | [SystemLog:0] | CreateBackThread...............
[INFO | 2024-01-13 14:59:25.639] | [NFCPluginManager.cpp:221:Init] | [PluginLog:0] | NFPluginManager Init................

```
  * 执行后，输入--exit，程序会退出，会有卸载引擎，释放资源的打印
```
[INFO | 2024-01-13 14:59:49.612] | [NFConsoleModule.cpp:288:OnTimer] | [PluginLog:0] | NFCConsoleModule SetServerStopping(true)................
[INFO | 2024-01-13 14:59:49.646] | [NFPluginLoader.cpp:75:__c_main] | [PluginLog:0] | Main Stop Server................
[INFO | 2024-01-13 14:59:49.646] | [NFCPluginManager.cpp:1325:StopServer] | [PluginLog:0] | NFPluginManager StopServer................
[INFO | 2024-01-13 14:59:49.646] | [NFCPluginManager.cpp:1310:CheckStopServer] | [PluginLog:0] | NFPluginManager CheckStopServer................
[INFO | 2024-01-13 14:59:49.646] | [NFCoroutineSchedule.cpp:64:OnStopServer] | [PluginLog:0] | NFCoroutineSchedule OnStopServer.................
[INFO | 2024-01-13 14:59:49.646] | [NFPluginLoader.cpp:90:__c_main] | [PluginLog:0] | Main Stop Server To Stop Server................
[INFO | 2024-01-13 14:59:49.646] | [NFCPluginManager.cpp:1280:SaveDB] | [PluginLog:0] | NFPluginManager SaveDB................
[INFO | 2024-01-13 14:59:49.646] | [NFPluginLoader.cpp:105:__c_main] | [PluginLog:0] | Main Stop Server To Save DB................
[INFO | 2024-01-13 14:59:49.646] | [NFCPluginManager.cpp:657:BeforeShut] | [PluginLog:0] | NFPluginManager BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCLogModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCConfigModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCTimerModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCEventModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCKernelModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCMonitorModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCConsoleModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCMessageModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCCoroutineModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:159:BeforeShut] | [PluginLog:0] | NFCTaskModule BeforeShut................
[INFO | 2024-01-13 14:59:49.646] | [NFCPluginManager.cpp:669:Shut] | [PluginLog:0] | NFPluginManager Shut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCLogModule Shut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCConfigModule Shut................
[INFO | 2024-01-13 14:59:49.646] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCTimerModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCEventModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCKernelModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCMonitorModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCConsoleModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCMessageModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCCoroutineModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:177:Shut] | [PluginLog:0] | NFCTaskModule Shut................
[INFO | 2024-01-13 14:59:49.647] | [NFCPluginManager.cpp:711:Finalize] | [PluginLog:0] | NFPluginManager Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCLogModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCConfigModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCTimerModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCEventModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCKernelModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCMonitorModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCConsoleModule Finalize................
[INFO | 2024-01-13 14:59:49.647] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCMessageModule Finalize................
[INFO | 2024-01-13 14:59:49.659] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCCoroutineModule Finalize................
[INFO | 2024-01-13 14:59:49.660] | [NFIPlugin.cpp:196:Finalize] | [PluginLog:0] | NFCTaskModule Finalize................
[WARNING | 2024-01-13 14:59:49.660] | [NFCDynLib.cpp:57:UnLoad] | [SystemLog:0] | UnLoadPlugin:libNFTutorialPlugin.so
[WARNING | 2024-01-13 14:59:49.660] | [NFCPluginManager.cpp:740:Finalize] | [SystemLog:0] | UnLoadPlugin:NFKernelPlugin
[WARNING | 2024-01-13 14:59:49.660] | [NFCDynLib.cpp:57:UnLoad] | [SystemLog:0] | UnLoadPlugin:libNFKernelPlugin.so

```