# 一、ES6（Escipt2015）的开发环境搭建
- 现在的Chrome浏览器已经支持ES6了，但是有些低版本的浏览器还是不支持ES6的语法，这就需要我们把ES6的语法自动的转变成ES5的语法。我们可以用Webpack、gulp、Babel来完成。这里用Babel。(IE10+、node.js、firefox、移动端)
- 在线编译、预先编译用babel
  - babel == browser.js
  - `<script src="browser.js" charset="utf-8"></script>`
    `<script type="text/babel"`

# 二、新特性
## 1、变量
### javascript的弊端：var变量（除非是严格模式）
   - （1）可以重复声明
   - （2）无法限制修改（如没有常量的概念）
   - （3）没有块级作用域 ( 语法块：{ } 、 if(){} 、for(){} )

### let不能重复声明，是变量--可以修改，块级作用域。 const不能重复声明，常量--不可修改，块级作用域。

### 块级作用域的作用：

## 2、函数（箭头函数）
- function 名字(){}     ()=>{}
- (1) 如果只有一个参数，()可以省
-（2）如果只有一个return，{}可以省
### 函数的参数
- 1、参数扩展 / 数组展开
  - a、收集参数,*rest parameter必须是最后一个。
    `function show(a,b,...args){}`

  - b、展开数组，展开后的效果，跟直接把数组的内容写在这儿一样。
    `let arr1=[1,2,3];`
    `let arr2=[4,5,6];`
    `let arr=[...arr1, ...arr2];`
    `alert(arr);`

- 2、默认参数
`function show(a, b=5, c=12){`
  `console.log(a,b,c);`
`}`
`show(99)`
  - 结果：99，5,12

- 3、解构赋值：
  - 1.左右两边结构必须一样
  - 2.右边必须是json、数组、字符串等等
  - 3.声明和赋值不能分开（必须在一句话里完成）
  `let [a,b,c]=[12,4,5]`
  `let {a,b,c}={a:1, b:5, c:8}`

## 3、数组
### map（映射）：一个对一个
[12,2,60] -- [不及格,不及格,及格]
[45,2,3] -- [{name:'blue',lever: 0, role:0},{name:'red',lever: 1, role:0},{name:'gold',lever: 0, role:0}]

### reduce（汇总）:一堆出来一个
- 算个总数 [12,20] => 32

- 算个平均数 [12,28] => 20



### filter（过滤器）

### forEach（循环（迭代））


## 4、字符串
### （1）多了两个新方法 startsWith endsWith
- 返回布尔值
- 做判断

### （2）字符串模板：反单引号``
- 直接把东西塞到字符串里面  ${东西}
- 可以换行

## 5、面向对象
- 多了class关键字、构造器和类分开了
- class里面直接加方法
- 最重要特性改变：继承的改变

### 应用：react
- 组件化--组件主要以class的形式存在
- 强依赖于jsx==babel==browser.js

## json对象

### 两个方法
- JSON.stringify(json)：转换成字符串
- JSON.parse：将字符串转换成json

### json的标准写法：
- （1）只能用双引号 
- （2）所有的名字都必须用引号包起来
`如：{"a":12,"b":3}; 和 {"a":"abc","b":5}`


### json的简写
- 简写1：名字（key）跟值(value) 一样的时候可以只写一个：
  `let a = 12; let b = 2; let json={a:a,b:b,c:55};`
  `let json={a:a,b:b,c:55};` 可简写成`let json={a,b,c:55};`
- 简写2：如果json理由方法 冒号跟function一起删
   `let json={a:12,show:function(){alert(this.a)}};`可以简写成：
   `let json={a:12,show(){alert(this.a)}};`

## 6、Promise--消除异步操作，用同步的方式，来书写异步代码。
- 异步请求：操作之间没啥关系，同时进行多个操作；代码更复杂
- 同步：同时只能做一件事；代码简单

### 有了Promise之后的异步 Promise.all
`Promise.all([$.ajax(),$.ajax()]).then(results=>{`
  `// 正确时候`
`}, err=>{`
  `// 错误时候`
`});`
### Promise.race 竞速
- 如：同时有5个资源，谁先来先读谁。


## 7、generator 生成器函数
- 普通函数：一路到底（高铁）
- generator函数：中间能停（出租车），踹一脚走一步
### yield 放弃执行
- 可以传参
- 又可以返回



## 8、模块化







