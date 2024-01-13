# 添加lua代码，并热更
  * 首先在plugin.lua里添加lua引擎
```
require "Common"

LoadPlugin =
{
	TutorialAllServer = {
		ServerPlugins = {
			-------------------------
			-----基础框架引擎-------------
			"NFKernelPlugin",
			--"NFTutorialPlugin",
			--"NFShmPlugin",
			"NFLuaScriptPlugin",
		};
		ServerType = NF_ST_NONE;
	},
}
```
  * 在Install/LuaScript目录下，添加目录Tutorial
  * 在Install/LuaScript/Tutorial目录下添加initTutorial.lua文件:
```
Tutorial = { }

function Tutorial.load_script_file()
	register_module(TutorialModule, "TutorialModule")
end

--加载所有的module
LuaNFrame.InsertLoadFunc(Tutorial.load_script_file)
```
  * 在Install/LuaScript/Tutorial目录下添加TutorialModule.lua文件:
```
TutorialModule = TutorialModule or {}

function TutorialModule.Init()
    NFLogError(NF_LOG_SYSTEMLOG, 0, "TutorialModule.Init")
    --10s执行一次定时器
    LuaNFrame.AddTimer("TutorialModule.OnTimer", 10)
    TutorialModule.idCount = 0
end

function TutorialModule.Execute()

end

function TutorialModule.Shut()
    NFLogError(NF_LOG_SYSTEMLOG, 0, "TutorialModule.Shut")
end

function TutorialModule.OnTimer()
    TutorialModule.idCount = TutorialModule.idCount + 1
    NFLogError(NF_LOG_SYSTEMLOG, 0, "TutorialModule.OnTimer TutorialModule.idCount:{}", TutorialModule.idCount)
    --NFLogError(NF_LOG_SYSTEMLOG, 0, "TutorialModule.OnTimer TutorialModule.idCount:{}********************", TutorialModule.idCount)
end
```
  * 编译好后，执行./NFPluginLoader --Plugin=../../TutorialPlugin --Server=TutorialAllServer --ID=1.13.2.3 --game=Tutorial 这里的--game用来查找lua目录
![86GWZKNWQ7Y(YMO)KB)EIBX](https://github.com/yigao/NFShmServer/assets/5827943/614bce12-5aff-41e7-afae-3973d612499a)


  * 任意修改TutorialModule.lua文件，在定时器里加代码，然后输入--reload执行热更
![ND{6~({4Z02`$2H KGP98O5](https://github.com/yigao/NFShmServer/assets/5827943/f32a3e5e-3b2c-4b80-9c7b-f0df16075884)

