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
    会有[WARNING | 2024-01-13 14:59:25.638] | [NFCDynLib.cpp:40:Load] | [SystemLog:0] | LoadPlugin:libNFTutorialPlugin.so的打印，说明加载成功