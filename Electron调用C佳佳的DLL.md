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
[参考文章](https://blog.csdn.net/Yoryky/article/details/106780254)