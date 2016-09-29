#深入理解overflow
####overflow的基本属性
1.visible： 对溢出内容不做处理，内容可能会超出容器。
2.hidden： 隐藏溢出容器的内容且不出现滚动条。 
3.scroll： 隐藏溢出容器的内容，溢出的内容将以卷动滚动条的方式呈现。 
4.auto： 当内容没有溢出容器时不出现滚动条，当内容溢出容器时出现滚动条，按需出现滚动条。此为body对象和textarea的默认值。 
####overflow-x.overflow-y
两者值相同时。overflow=overflow-x+overflow-y
不同时，当两者其一设置为hidden/sroll/auto时,另一个为visible,则visible会被重置为auto。
