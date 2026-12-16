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
## 三、模板语法

Vue 使用一种基于 HTML 的模板语法，使我们能够声明式地将其组件实例的数据绑定到呈现的 DOM 上。所有的 Vue 模板都是语法层面合法的 HTML，可以被符合规范的浏览器和 HTML 解析器解析。

### 文本插值

最基本的数据绑定形式是文本插值，它使用的是“Mustache”语法 (即双大括号)：

```template
<template>
  <p>{{ msg }}</p>
</template>


<script>
export default {
  data(){
    return{
      msg:"你好"
     }
   }
}
</script>
```

双大括号标签会被替换为[相应组件实例中](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html#declaring-reactive-state) `msg` 属性的值。同时每次 `msg` 属性更改时它也会同步更新。

### 原始 HTML

双大括号会将数据解释为纯文本，而不是 HTML。若想插入 HTML，你需要使用 [`v-html` 指令](https://cn.vuejs.org/api/built-in-directives.html#v-html)：

```template
<template>
  <p>纯文本: {{ rawHtml }}</p>
  <p>html: <span v-html="rawHtml"></span></p>
</template>
<script>
export default {
  data(){
    return{
      rawHtml:"<a href='https://www.baidu.com'>百度</a>"
     }
   }
}
</script>
```

### 使用 JavaScript 表达式

每个绑定仅支持**单一表达式**，也就是一段能够被求值的 JavaScript 代码。一个简单的判断方法是是否可以合法地写在 `return` 后面

```template
<template>
  <p>{{ number + 1 }}</p>
  <p>{{ ok ? 'YES' : 'NO' }}</p>
  <p>{{ message.split('').reverse().join('') }}</p>
</template>


<script>
export default {
  data(){
    return{
      number:10,
      ok:true,
      message:"大家好"
     }
   }
}
</script>
```

<!-- 这是一个语句，而非表达式 -->
{{ var a = 1 }}

<!-- 条件控制也不支持，请使用三元表达式 -->
{{ if (ok) { return message } }}

## 四、属性绑定

双大括号不能在 HTML attributes 中使用。想要响应式地绑定一个 attribute，应该使用 `v-bind` 指令

```template
<template>
  <div v-bind:id="dynamicId" v-bind:class="dynamicClass">AppID</div>
</template>
<script>
export default {
  data(){
    return{
      dynamicId:"appid",
      dynamicClass:"appclass"
     }
   }
}
</script>
<style>
.appclass{
  color: red;
  font-size: 20px;
}
</style>
```

`v-bind` 指令指示 Vue 将元素的 `id` attribute 与组件的 `dynamicId` 属性保持一致。如果绑定的值是 `null` 或者 `undefined`，那么该 attribute 将会从渲染的元素上移除

### 简写

因为 `v-bind` 非常常用，我们提供了特定的简写语法

```template
<div :id="dynamicId" :class="dynamicClass"></div>
```

### 布尔型 Attribute

布尔型 attribute 依据 true / false 值来决定 attribute 是否应该存在于该元素上,`disabled`就是最常见的例子之一

```template
<template>
  <button :disabled="isButtonDisabled">Button</button>
</template>
<script>
export default {
  data(){
    return{
      isButtonDisabled:true
     }
   }
}
</script>
```

### 动态绑定多个值

如果你有像这样的一个包含多个 attribute 的 JavaScript 对象

```template
<template>
  <div v-bind="objectOfAttrs">动态绑定多个值</div>
</template>
<script>
export default {
  data() {
    return {
      objectOfAttrs: {
        id: 'container',
        class: 'wrapper'
       }
     }
   }
}
</script>
```

## 五、条件渲染

`v-if`  

`v-else`

 `v-else-if`  

用于条件性地渲染一块内容。这块内容只会在指令的表达式返回真值时才被渲染

```template
<template>
    <div>
        <h3>v-if演示</h3>
        <p v-if="isShow">显示</p>
        <p v-else>隐藏</p>
        <button @click="isShow = !isShow">切换</button>
        <h3>v-else-if演示</h3>
        <p v-if="num > 10">大于10</p>
        <p v-else-if="num === 10">等于10</p>
        <p v-else>小于10</p>
    </div>
</template>

<script>

export default {
    data() {
        return {
            isShow: true,
            num: 10
        }
    },
}
</script>
```

`v-show` 另一个可以用来按条件显示一个元素的指令。其用法基本一样：

```template
<template>
    <div>
        <h3>v-show演示</h3>
        <p v-show="isShow">显示</p>
    </div>
</template>

<script>

export default {
    data() {
        return {
            isShow: false
        }
    },
}
</script>
```

不同之处在于 `v-show` 会在 DOM 渲染中保留该元素；`v-show` 仅切换了该元素上名为 `display` 的 CSS 属性。

`v-show` 不支持在 `<template>` 元素上使用，也不能和 `v-else` 搭配使用。



`v-if` vs. `v-show`

`v-if` 是“真实的”按条件渲染，因为它确保了在切换时，条件区块内的事件监听器和子组件都会被销毁与重建。

`v-if` 也是**惰性**的：如果在初次渲染时条件值为 false，则不会做任何事。条件区块只有当条件首次变为 true 时才被渲染。

相比之下，`v-show` 简单许多，元素无论初始条件如何，始终会被渲染，只有 CSS `display` 属性会被切换。

总的来说，`v-if` 有更高的切换开销，而 `v-show` 有更高的初始渲染开销。因此，如果需要频繁切换，则使用 `v-show` 较好；如果在运行时绑定条件很少改变，则 `v-if` 会更合适。

## 六、列表渲染

 `v-for` 

我们可以使用 `v-for` 指令基于一个数组来渲染一个列表。`v-for` 指令的值需要使用 `item in items` 形式的特殊语法，其中 `items` 是源数据的数组，而 `item` 是迭代项的**别名**，支持使用可选的第二个参数表示当前项的位置索引

```template
<template>
    <div>
        <h3>v-for演示</h3>
        <ul>
            <li v-for="(item, index) in list" :key="index">{{ item }}</li>
        </ul>
    </div>
</template>

<script>

export default {
    data() {
        return {
            list: ['Item 1', 'Item 2', 'Item 3']
        }
    },
}
</script>
```

 `v-for`  与对象

你也可以使用 `v-for` 来遍历一个对象的所有属性。遍历的顺序会基于对该对象调用 `Object.values()` 的返回值来决定。

```template
<template>
  <div>
    <h3>v-for演示</h3>
    <ul>
      <li v-for="(value, key) in person" :key="key">{{ key }}: {{ value }}</li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      list: ["Item 1", "Item 2", "Item 3"],
      person: {
        name: "John Doe",
        age: 30
      }
    };
  },
  
};
</script>

```

## 七、事件处理

我们可以使用 `v-on` 指令 (简写为 `@`) 来监听 DOM 事件，并在事件触发时执行对应的 JavaScript。用法：`v-on:click="handler"` 或 `@click="handler"`。

事件处理器 (handler) 的值可以是：

1. **内联事件处理器**：事件被触发时执行的内联 JavaScript 语句 (与 `onclick` 类似)。
2. **方法事件处理器**：一个指向组件上定义的方法的属性名或是路径。

```template
<template>
  <div>
    <h3>内联事件处理器演示</h3>
    <button v-on:click="count++">Add</button>
    <p>{{ count }}</p>
    <h3>方法事件处理器演示</h3>
    <button @click="addCount">Add</button>
    <p>{{ count }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      count: 0,
    };
  },
  methods: {
    addCount() {
        ++this.count;
    },
  },
};
</script>
```

