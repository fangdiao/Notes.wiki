#深入理解overflow
####overflow的基本属性
1.visible： 对溢出内容不做处理，内容可能会超出容器。
2.hidden： 隐藏溢出容器的内容且不出现滚动条。 
3.scroll： 隐藏溢出容器的内容，溢出的内容将以卷动滚动条的方式呈现。 
4.auto： 当内容没有溢出容器时不出现滚动条，当内容溢出容器时出现滚动条，按需出现滚动条。此为body对象和textarea的默认值。 
####overflow-x.overflow-y
两者值相同时。overflow=overflow-x+overflow-y
不同时，当两者其一设置为hidden/sroll/auto时,另一个为visible,则visible会被重置为auto。
####html,body滚动条
浏览器默认滚动条均来自html,IE6,7默认sroll,IE8+，默认auto,
####overflow的padding-bottom缺失现象
Chrome浏览器不缺失，其他所有浏览器都缺失，导致不一样的scrollHeight（元素内容高度）。
####滚动条宽度机制
滚动条会占用浏览器的可用宽度，高度，占用容器空间，可能会导致布局出错。使用自适应布局，或者为滚动条预留高宽度
####出现滚动条水平居中跳动问题修复
`padding-left:calc(100vw-100%);`100vw：浏览器高度，100%：可用内容宽度
####滚动条自定义
![](http://images-10067452.cos.myqcloud.com/9%7B%4089F8SUHQW%7B_5GIG%5BCA~P.png)