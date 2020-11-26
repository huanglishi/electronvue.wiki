1.安装命令：
```
npm install --save serialport                                                                                                                          
```
2.重新编译：
```
 npm install --save-dev electron-rebuild
./node_modules/.bin/electron-rebuild      
```
# 报错处理
1。一种错误
```
TypeError: Cannot read property 'indexOf' of undefined
```
2.第二种错误
```
App threw an error during load
Error: The module '\\?\E:\Project\electron\develop\cerp\node_modules\@serialport\bindings\build\Release\bindings.node'
```
解决：
```
#1.卸载 serialport
npm uninstall serialport
#2.安装
npm install --save serialport
#从新编译
./node_modules/.bin/electron-rebuild    
```
