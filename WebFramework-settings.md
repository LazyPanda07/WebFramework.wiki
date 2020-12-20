WebFramework uses this list of settings:

in WebServer section:
1. port(default: 80)
2. timeout(default: 0) //wait for connection (0 means infinite wait)

in WebFramework section:
1. settingsPath(default: web.xml) //contains executors description
2. loadSource[](default: current) //array of executors sources(current process, dlls)
3. assetsPath(default: assets) //path to folder with files for ResourceExecutor
4. usingAssetsCache(default: true) //setting for ResourceExecutor(if ResourceExecutor load asset first time, it holds in cache)