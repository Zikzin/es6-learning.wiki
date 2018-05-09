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
- 1、参数扩展/展开
  - a、收集参数,*rest parameter必须是最后一个。
    `function show(a,b,...args){}`

  - b、展开数组，展开后的效果，跟直接把数组的内容写在这儿一样。
    `let arr1=[1,2,3];`
    `let arr2=[4,5,6];`
    `let arr=[...arr1, ...arr2];`
    `alert(arr);`
- 2、默认参数


## 3、数组


### 4、字符串


## 5、面向对象


## 6、Promise


## 7、generator


## 8、模块化




