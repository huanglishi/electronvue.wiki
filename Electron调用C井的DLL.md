# 1.安装依赖包
在package.js手动添加
```
 "dependencies": {
    "core-js": "^3.6.5",
    "electron-updater": "^4.3.5",
    "ffi-napi": "^3.0.1",
    "serialport": "^9.0.2",
    "sqlite3": "^5.0.0",
    "vue": "^2.6.11",
    "vue-router": "^3.2.0",
+    "electron-edge-js": "^12.8.1",
    "vuex": "^3.4.0"
  },
```
然后在``npm install``
## 报错处理
```
Uncaught Error: Cannot find module 'E:\Project\electron\develop\cerp\node_modules\electron\dist\resources\electron.asar\renderer\native\win32\x64\12.14.1\edge_nativeclr'
    at webpackEmptyContext (eval at ./node_modules/electron-edge-js/lib sync recursive (app.js:1088), <anonymous>:2:10)
    at eval (edge.js?3e21:65)
    at Object../node_modules/electron-edge-js/lib/edge.js (chunk-vendors.js:1105)
    at __webpack_require__ (app.js:854)
    at fn (app.js:151)
    at eval (Home.vue?76f2:37)
    at Module../node_modules/cache-loader/dist/cjs.js?!./node_modules/babel-loader/lib/index.js!./node_modules/cache-loader/dist/cjs.js?!./node_modules/vue-loader/lib/index.js?!./src/views/Home.vue?vue&type=script&lang=js& (app.js:1019)
    at __webpack_require__ (app.js:854)
    at fn (app.js:151)
    at eva
```
### 解决方法
在vue.config.js下的``externals``添加``'electron-edge-js'``原生模块名字
```
module.exports = {
    pluginOptions: {
      electronBuilder: {
        nodeIntegration: true,//需要在fs或sqlite渲染器过程中使用本机模块
+        externals: ['serialport','electron-edge-js'], //这里是你使用的原生模块名字列表，改成自己的即可
}}}
```

