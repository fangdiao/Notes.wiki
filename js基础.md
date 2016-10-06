####js注释
//单行注释，/*  */多行注释
####变量命名
必须使用英文字母，下划线（_），美元符号（$）开始。由多个字母、数字、_、$  组成
####alert消息对话框
我们在访问网站的时候，有时会突然弹出一个小窗口，上面写着一段提示信息文字。如果你不点击“确定”，就不能对网页做任何操作，这个小窗口就是使用alert实现的
####confirm消息对话框
confirm 消息对话框通常用于允许用户做选择的动作，如：“你对吗？”等。弹出对话框(包括一个确定按钮和一个取消按钮)。
####prompt消息对话框
弹出消息对话框,通常用于询问一些需要与用户交互的信息。弹出消息对话框（包含一个确定按钮、取消按钮与一个文本输入框）。
prompt(str1,str2)   str1:显示在消息对话框中的文本  str2:文本框中的内容，可以修改
####打开新窗口（window.open）
1.语法
window.open([URL], [窗口名称], [参数字符串])

2.参数说明
    URL：可选参数，在窗口中要显示网页的网址或路径。如果省略这个参数，或者它的值是空字符串，那么窗口就不显示任何文档。
    窗口名称：可选参数，被打开窗口的名称。

    1.该名称由字母、数字和下划线字符组成。

    2."_top"、"_blank"、"_self"具有特殊意义的名称。

       _blank：在新窗口显示目标网页

       _self：在当前窗口显示目标网页

       _top：框架网页中在上部窗口中显示目标网页

    3.相同 name 的窗口只能创建一个，要想创建多个窗口则 name 不能相同。

    4.name 不能包含有空格。

    参数字符串：可选参数，设置窗口参数，各参数用逗号隔开。

参数表

![](http://images-10067452.cos.myqcloud.com/github-fangdiao/LQ1KETZ430BT%60NW%4089KJPN5.png)

####关闭窗口
用法：`window.close();`关闭本窗口。`<窗口对象>.close();`关闭指定窗口。

####认识DOM
将HTML代码分解为DOM节点层次图:

![](http://images-10067452.cos.myqcloud.com/github-fangdiao/%5B04_%28%25%7D4%7B5BPL%7BZQ%5DJ%24%60RCO.png)

HTML文档可以说由节点构成的集合，三种常见的DOM节点:

1. 元素节点：上图中html、body、p等都是元素节点，即标签。

2. 文本节点:向用户展示的内容，如li中的JavaScript、DOM、CSS等文本。

3. 属性节点:元素属性，如a标签的链接属性href="http://www.imooc.com"。

####通过id获取元素
 ` =document.getElementById(“id”)`
####innerHTML属性
innerHTML属性用于获取或替换 HTML 元素的内容 
####改变HTML样式
`Object.style.property=new style;`

注意:Object是获取的元素对象，如通过document.getElementById("id")获取的元素。

代码示例

![](http://images-10067452.cos.myqcloud.com/github-fangdiao/V%28M6MXWMVU%7BVDTF%296RVYG6A.png)

####显示和隐藏（display属性）
none:隐藏，block:显示

####控制类名（className 属性）
作用：获取和改变类名。为网页的某个元素指定一个类名，来改变其外观

看下面代码，获得 <p> 元素的 class 属性和改变className

![](http://images-10067452.cos.myqcloud.com/github-fangdiao/55GWV%5DGBTEM~6CZ%246P_~ASW.png)

