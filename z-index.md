#深入理解z-index
####z-index与定位元素
z-index只对定位元素起作用
####层叠水平
七阶层叠水平
![](http://images-10067452.cos.myqcloud.com/github-fangdiao/71231534_2.jpg)
####z-index与层叠上下文
1.定位元素默认`z-index:auto;`可以看成是`z-index:0;`
2.z-index不为auto的定位元素会创建层叠上下文。
3.z-index层叠顺序的比较止步于父级层叠上下文
####其他CSS属性与层叠上下文（不止z-index）

![](http://images-10067452.cos.myqcloud.com/github-fangdiao/H2NI5VY%24O0_%24V%24IGORLBUEL.png)

对于非浮层元素，避免设置z-index值，z-index值没有任何道理需要超过2
