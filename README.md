# vue-study
## 一、什么是Vue
Vue (发音为 /vjuː/，类似 view) 是一款用于构建用户界面的 JavaScript 框架。它基于标准 HTML、CSS 和 JavaScript 构建，并提供了一套声明式的、组件化的编程模型，帮助你高效地开发用户界面。无论是简单还是复杂的界面，Vue 都可以胜任。

> Vue官网地址：https://cn.vuejs.org/ 
## 二、创建第一个Vue应用
### 前提条件
- 熟悉命令行
- 已安装 ^22.18.0 || >=24.12.0 版本的 Node.js

确保你安装了最新版本的 [Node.js](https://nodejs.org/)，并且你的当前工作目录正是打算创建项目的目录。在命令行中运行以下命令：

```js
#这一指令将会安装并执行 [create-vue](https://github.com/vuejs/create-vue)，它是 Vue 官方的项目脚手架工具
npm create vue@latest
```

在项目被创建后，通过以下步骤安装依赖并启动开发服务器：

```js
cd <your-project-name>
npm install
npm run dev
```

### 项目结构

```js
.vscode     --- 当前项目的VSCode配置目录
node_modules   --- 运行依赖
public      --- 资源目录
src       --- 源码
.gitignore    --- git忽略文件
index.html    --- 入口HTML文件
package.json   --- 信息描述文件
README.md    --- 注释文件
vite.config.js  --- Vue配置文件 
```

