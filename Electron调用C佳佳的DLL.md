安装报错：
``ffi-napi@3.0.1 install: `node-gyp-build```
1.现在执行
```
1、
npm i -g node-gyp
2.
npm install ffi-napi --save                                                                                                                               
```
引用报错
```
Uncaught Error: No native build was found for platform=win32 arch=x64 runtime=electron abi=80 uv=1 libc=glibc node=12.14.1 electron=9.3.4 webpack=true
loaded from: E:\Project\electron\develop\cerp\node_modules\electron\dist\resources\electron.asar
```
解决方法：在vue.config.js添加 ``new webpack.ExternalsPlugin("commonjs", ["ffi-napi"])``
```
 configureWebpack: {
        plugins:[
            new webpack.DefinePlugin({
                __resources: `"${path.join(__dirname, './resources').replace(/\\/g, '\\\\')}"`,
            }),
    +        new webpack.ExternalsPlugin("commonjs", ["ffi-napi"])
        ]
    },
```
4.报错
```

gyp ERR! configure error
gyp ERR! stack Error: Can't find Python executable "python2.7", you can set the PYTHON env variable.
gyp ERR! stack     at PythonFinder.failNoPython (E:\Project\electron\develop\berp\node_modules\node-gyp\lib\configure.js:484:19)
gyp ERR! stack     at PythonFinder.<anonymous> (E:\Project\electron\develop\berp\node_modules\node-gyp\lib\configure.js:509:16)
gyp ERR! stack     at callback (E:\Project\electron\develop\berp\node_modules\graceful-fs\polyfills.js:295:20)
gyp ERR! stack     at FSReqCallback.oncomplete (fs.js:183:21)
gyp ERR! System Windows_NT 10.0.18363
gyp ERR! command "D:\\Program Files\\nodejs\\node.exe" "E:\\Project\\electron\\develop\\berp\\node_modules\\node-gyp\\bin\\node-gyp.js" "rebuild"
gyp ERR! cwd E:\Project\electron\develop\berp\node_modules\ffi-napi
gyp ERR! node -v v14.15.0
gyp ERR! node-gyp -v v3.8.0
gyp ERR! not ok
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.1.3 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.1.3: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\watchpack-chokidar2\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\webpack-dev-server\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})

npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! ffi-napi@3.0.1 install: `node-gyp-build`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the ffi-napi@3.0.1 install script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\huang\AppData\Roaming\npm-cache\_logs\2020-11-26T19_25_58_247Z-debug.log
```
解决：
```
npm config set python python2.7
npm config set msvs_version 2017
PYTHON = D:\Python27\python.exe

```
[参考文章](https://blog.csdn.net/Yoryky/article/details/106780254)