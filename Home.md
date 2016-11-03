# Welcome to the Front-End-Developer-Questions wiki!

# 目录
* 1. [JavaScript部分](#JavaScript)
* 2. CSS部分
* 3. HTML部分

<a name="JavaScript"></a>
# JavaScript部分
* Q1：介绍JavaScript的基本数据类型。
> ES5下共有六种：Undefined，Null，Boolean，Number和String，还含有一种复杂数据类型—Object  

* Q2：JavaScript原型，原型链 ? 有什么特点？
>1.不要在同一行声明多个变量。
2.请使用 ===/!==来比较true/false或者数值
3.使用对象字面量替代new Array这种形式
4.不要使用全局函数。
5.Switch语句必须带有default分支
6.函数不应该有时候有返回值，有时候没有返回值。
7.For循环必须使用大括号
8.If语句必须使用大括号
9.for-in循环中的变量 应该使用var关键字明确限定作用域，从而避免作用域污染。

* Q3：JavaScript有几种类型的值？（堆：原始数据类型和 栈：引用数据类型），你能画一下他们的内存图吗？
> 1.JS中每个函数都存在有一个原型对象属性prototype。并且所有函数的默认原型都是Object的实例。2.每个继承父函数的子函数的对象都包含一个内部属性_proto_。该属性包含一个指针，指向父函数的prototype。若父函数的原型对象的_proto_属性为再上一层函数。在此过程中就形成了原型链。3.原型链实现了继承。原型链存在两个问题：a 包含引用类型值的原型属性会被所有实例共享。b 在创建子类型时，无法向超类型的构造函数中传递参数。特点：JavaScript对象是通过引用来传递的，我们创建的每个新对象实体中并没有一份属于自己的原型副本。当我们修改原型时，与之相关的对象也会继承这一改变。当我们需要一个属性的时，Javascript引擎会先看当前对象中是否有这个属性， 如果没有的话，就会查找他的Prototype对象是否有这个属性，如此递推下去，一直检索到 Object 内建对象。

* Q4：Javascript如何实现继承？
> 基本数据类型存储在栈中，引用数据类型（对象）存储在堆中，指针放在栈中。两种类型的区别是：存储位置不同；原始数据类型直接存储在栈(stack)中的简单数据段，占据空间小、大小固定，属于被频繁使用数据，所以放入栈中存储；引用数据类型存储在堆(heap)中的对象,占据空间大、大小不固定,如果存储在栈中，将会影响程序运行的性能；引用数据类型在栈中存储了指针，该指针指向堆中该实体的起始地址。当解释器寻找引用值时，会首先检索其在栈中的地址，取得地址后从堆中获得实体。

* Q5：Javascript创建对象的几种方式？
> 构造继承，原型继承，（实例继承，拷贝继承）。构造函数继承可以将构造函数的属性拷贝给实例（＊.call(this,[])）。但是缺点是无法实现函数复用。原型继承可以实现函数复用，但是所有实例共享一个属性，任意一个实例改变原型属性都会改变其它实例的属性值。推荐采用构造函数继承传递属性（拷贝），原型继承传递方法.

* Q6：Javascript作用链域?
>当代码在一个环境中执行时，会创建变量对象的一个作用域链。如果是个函数，则将其活动对象作为变量对象。活动对象在最开始只包含一个arguments对象。而下一个变量对象则来自下一个包含环境。如此一直延续到全局执行环境，这种组织形式即为作用域链。内部函数可访问外部变量，外部变量无法访问内部函数。注意：js没有块级作用域，若要形成块级作用域，可通过（function（）｛｝）（）；立即执行的形式实现。

* Q7：谈谈This对象的理解？
> this总是指向函数的直接调用者（而非间接调用者）；
如果有new关键字，this指向new出来的那个对象；
在事件中，this指向触发这个事件的对象，特殊的是，IE中的attachEvent中的this总是指向全局对象Window

* Q8：eval是做什么的？
> 计算某个字符串，并执行其中的的 JavaScript 代码。eval(string)。应该避免使用eval，不安全，非常耗性能（2次，一次解析成js语句，一次执行）。由JSON字符串转换为JSON对象的时候可以用eval，var obj =eval('('+ str +')');

* Q9：什么是window对象? 什么是document对象?
> Window对象代表浏览器中打开的一个窗口。document对象代表整个HTML文档。实际上，document对象是window对象的对象属性。

* Q10：null，undefined的区别？
> null表示一个对象被定义了，但存放的是空指针。undefined 表示这个值不存在。typeof（null）－object；typeof（undefined）－undefined。

* Q11：["1", "2", "3"].map(parseInt) 答案是多少？
>  [1,NAN,NAN]

* Q12：什么是闭包（closure），为什么要用它？
>闭包指的是一个函数可以访问另一个函数作用域中变量的函数。常见的构造方法，是在一个函数内部定义另外一个函数。内部函数可以引用外层的参数和变量；参数和变量不会被垃圾回收机制回收。注意，闭包的原理是作用域链，所以闭包访问的上级作用域中的变量是个对象，其值为其运算结束后的最后一个值。除非用立即执行函数来解决。
  闭包常用的两种应用方式：_**1）函数作为返回值； 2）函数作为方法的参数**_

* javascript 代码中的"use strict";是什么意思 ? 使用它区别是什么？
> use strict是一种ECMAscript 5 添加的（严格）运行模式,这种模式使得 Javascript 在更严格的条件下运行,使JS编码更加规范化的模式,消除Javascript语法的一些不合理、不严谨之处，减少一些怪异行为。目前支持的浏览器为IE10+，Firefox 4+，Safari 5.1+和Chrome。默认支持的糟糕特性都会被禁用，比如不能用with，也不能在意外的情况下给全局变量赋值全局变量的显示声明,函数必须声明在顶层，不允许在非函数代码块内声明函数,arguments.callee也不允许使用；消除代码运行的一些不安全之处，保证代码运行的安全,限制函数中的arguments修改，严格模式下的eval函数的行为和非严格模式的也不相同;提高编译器效率，增加运行速度；为未来新版本的Javascript标准化做铺垫。

* 如何判断一个对象是否属于某个类？

* new操作符具体干了什么呢?

* 用原生JavaScript的实现过什么功能吗？

* Javascript中，有一个函数，执行时对象查找时，永远不会去查找原型，这个函数是？

* 对JSON的了解？

* [].forEach.call($$("*"),function(a){ a.style.outline="1px solid #"+(~~(Math.random()*(1<<24))).toString(16) }) 能解释一下这段代码的意思吗？

* js延迟加载的方式有哪些？

* Ajax 是什么? 如何创建一个Ajax？

* 同步和异步的区别?

* 如何解决跨域问题?

* 页面编码和被请求的资源编码如果不一致如何处理？

* 模块化开发怎么做？

* AMD（Modules/Asynchronous-Definition）、CMD（Common Module Definition）规范区别？

* requireJS的核心原理是什么？（如何动态加载的？如何避免多次加载的？如何 缓存的？）

* 让你自己设计实现一个requireJS，你会怎么做？

* 谈一谈你对ECMAScript6的了解？

* ECMAScript6 怎么写class么，为什么会出现class这种东西?

* 异步加载的方式有哪些？

* documen.write和 innerHTML的区别?

* DOM操作——怎样添加、移除、移动、复制、创建和查找节点?

* .call() 和 .apply() 的含义和区别？

* 数组和对象有哪些原生方法，列举一下？

* JS 怎么实现一个类。怎么实例化这个类

* JavaScript中的作用域与变量声明提升？

* 如何编写高性能的Javascript？

* 那些操作会造成内存泄漏？

* JQuery的源码看过吗？能不能简单概况一下它的实现原理？

* jQuery.fn的init方法返回的this指的是什么对象？为什么要返回this？

* jquery中如何将数组转化为json字符串，然后再转化回来？

* jQuery 的属性拷贝(extend)的实现原理是什么，如何实现深拷贝？

* jquery.extend 与 jquery.fn.extend的区别？

* jQuery 的队列是如何实现的？队列可以用在哪些地方？

* 谈一下Jquery中的bind(),live(),delegate(),on()的区别？

* JQuery一个对象可以同时绑定多个事件，这是如何实现的？

* 是否知道自定义事件。jQuery里的fire函数是什么意思，什么时候用？

* jQuery 是通过哪个方法和 Sizzle 选择器结合的？（jQuery.fn.find()进入Sizzle）

* 针对 jQuery性能的优化方法？

* Jquery与jQuery UI有啥区别？

* JQuery的源码看过吗？能不能简单说一下它的实现原理？

* jquery 中如何将数组转化为json字符串，然后再转化回来？

* jQuery和Zepto的区别？各自的使用场景？

* 针对 jQuery 的优化方法？

* Zepto的点透问题如何解决？

* jQueryUI如何自定义组件?

* 需求：实现一个页面操作不会整页刷新的网站，并且能在浏览器前进、后退时正确响应。给出你的技术实现方案？

* 如何判断当前脚本运行在浏览器还是node环境中？（阿里）

* 移动端最小触控区域是多大？

* jQuery 的 slideUp动画 ，如果目标元素是被外部事件驱动, 当鼠标快速地连续触发外部元素事件, 动画会滞后的反复执行，该如何处理呢?

* 把 Script 标签 放在页面的最底部的body封闭之前 和封闭之后有什么区别？浏览器会如何解析它们？

* 移动端的点击事件的有延迟，时间是多久，为什么会有？ 怎么解决这个延时？（click 有 300ms 延迟,为了实现safari的双击事件的设计，浏览器要知道你是不是要双击操作。）

* 知道各种JS框架(Angular, Backbone, Ember, React, Meteor, Knockout...)么? 能讲出他们各自的优点和缺点么?

* Underscore 对哪些 JS 原生对象进行了扩展以及提供了哪些好用的函数方法？

* 解释JavaScript中的作用域与变量声明提升？

* 那些操作会造成内存泄漏？

* JQuery一个对象可以同时绑定多个事件，这是如何实现的？

* Node.js的适用场景？

* (如果会用node)知道route, middleware, cluster, nodemon, pm2, server-side rendering么?

* 解释一下 Backbone 的 MVC 实现方式？

* 什么是“前端路由”?什么时候适合使用“前端路由”? “前端路由”有哪些优点和缺点?

* 知道什么是webkit么? 知道怎么用浏览器的各种工具来调试和debug代码么?

* 如何测试前端代码么? 知道BDD, TDD, Unit Test么? 知道怎么测试你的前端工程么(mocha, sinon, jasmin, qUnit..)?

* 前端templating(Mustache, underscore, handlebars)是干嘛的, 怎么用?

* 简述一下 Handlebars 的基本用法？

* 简述一下 Handlerbars 的对模板的基本处理流程， 如何编译的？如何缓存的？

* 用js实现千位分隔符?(来源：前端农民工，提示：正则+replace)

* 检测浏览器版本版本有哪些方式？

* 我们给一个dom同时绑定两个点击事件，一个用捕获，一个用冒泡，你来说下会执行几次事件，然后会先执行冒泡还是捕获