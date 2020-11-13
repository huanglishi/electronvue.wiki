
关于开放源代码和现代编程语言生态系统的美丽之处之一是，您将要编写的代码很有可能已经被编写。

有大量的Node.js软件包，在您和我之间，它们通常是由比我聪明的人编写的，这些人想到了很多我梦dream以求的东西。正如他们所说，站在巨人的肩膀上。
# 入门
对于本文，我将讨论同时使用npm和yarn。如果您是我们的爬虫友好站点的狂热读者，则可能已经在其他Node.js文章中看到了这两个命令。

对于新党，npm并yuarn是Node.js的包管理器 它们都为您的项目利用package.json文件，并且功能非常相似。

我不是要就哪一种更好而展开一场火焰大战，但npm由于它无处不在，所以我很赞成。

打我，哈利克。

如果您已经在本地安装了Node.js，则可能已经npm安装了。如果您想继续使用yarn，可以在此处查看其安装说明。

根据您的系统，您还可以咨询友好的社区包管理器并以这种方式进行安装。

另外，我们将在全球范围内安装东西，并将其作为依赖项安装到项目中。您可以很好地使用您现有的项目，也可以在/tmp目录中创建一个虚拟项目，如下所示：
```
$ mkdir /tmp/gator-project
$ cd /tmp/gator-project
$ npm init -y
```
这将创建一个``package.json``文件，我们将在其中添加和删除软件包。
# 将开发依赖项添加到项目中
并非所有的依赖关系都是平等创建的，因为某些依赖关系仅在进行开发时才需要。这些依赖关系虽然很重要，但可能会降低生产部署的速度，因为它们需要花费一些时间来安装，并且永远都不会碰到代码。

开发依赖项的示例是测试实用程序，例如mocha或jest。对于那些类型的依赖项，我们可以按原样安装它们，并将其添加到devDependencies我们的部分中package.json：
```
# With NPM
$ npm install --save-dev mocha
# Shorthand version
$ npm i -D mocha
# With Yarn
$ yarn add --dev mocha
# Shorthand version
$ yarn add -D mocha
```
# 将生产依赖项添加到项目中
其他依赖关系对应用程序来说是至关重要的，无论是否为开发环境，都应始终安装。我们称这些为生产依存关系，并且倾向于包含类似express或的软件包react。

将生产依赖项添加到项目就像添加开发依赖项一样容易，但是它将被添加到dependencies我们的部分中package.json：
```
# With NPM
$ npm install --save express
# Shorthand version
$ npm i -P express
# With Yarn
$ yarn add express
```
# 全局安装软件包
时您想在当前项目之外安装软件包，因此该软件包可用于系统上的所有项目。这些是在全球范围内安装的，非常适合包含您要与其他命令行实用程序一起运行的命令行实用程序的软件包：
```
# With NPM
$ npm install --global json
# Shorthand version
$ npm i -g json
# With Yarn
$ yarn global add json
```
# 从项目中删除依赖项
在每个项目的生命中，总会有一个曾经似乎是个好主意的依赖不再起作用的时代。不必太伤心，删除代码始终是一件好事（假设您有适当的测试掩盖以确保您没有破坏任何东西）。

要从项目中删除开发或生产依赖项，我们只需卸载或删除它：
```
# With NPM
$ npm uninstall jest
# Shorthand version
$ npm r jest
# With Yarn
$ yarn remove jest
```
这将从中删除内容，node_modules并从中删除依赖项package.json。根据任一命令的版本，您可能还会看到锁定文件的更新。

# 全局安装软件包
有时您想在当前项目之外安装软件包，因此该软件包可用于系统上的所有项目。这些是在全球范围内安装的，非常适合包含您要与其他命令行实用程序一起运行的命令行实用程序的软件包：

```
# With NPM
$ npm install --global json
# Shorthand version
$ npm i -g json
# With Yarn
$ yarn global add json
```
# 从项目中删除依赖项
在每个项目的生命中，总会有一个曾经似乎是个好主意的依赖不再起作用的时代。不必太伤心，删除代码始终是一件好事（假设您有适当的测试掩盖以确保您没有破坏任何东西）。

要从项目中删除开发或生产依赖项，我们只需卸载或删除它：
```
# With NPM
$ npm uninstall jest
# Shorthand version
$ npm r jest
# With Yarn
$ yarn remove jest
```

这将从中删除内容，node_modules并从中删除依赖项package.json。根据任一命令的版本，您可能还会看到锁定文件的更新。
# 全局卸载软件包
删除全局安装的软件包与从项目中删除一个软件包相同，但是我们需要像在安装全局软件包时那样传入全局参数：
```
# With NPM
$ npm uninstall --global json
# Shorthand version
$ npm r -g json
# With Yarn
$ yarn global remove json
```
