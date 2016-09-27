# 深入学习magrin
##margin与可视尺寸
可改变可视尺寸，适用于没有设定width/height的普通的block水平元素，只适用于水平方向尺寸。可实现一侧定宽的自适应布局；
##CSS margin于百分比单位
margin的百分比值都是相对于宽度计算的
##绝对定位的margin百分比值
margin的百分比相对于第一个定位祖先元素（absolute/relative/fixed）的宽度计算。
##margin重叠
发生在block水平元素（不包括浮动或定位元素），只发生在垂直方向。
##margin-top重叠
1.父元素非块状格式化上下文元素。方法：父元素设置`overflow:hidden;`

2.父元素没有border-top。方法：`borer-top:;`

3.父元素没有padding-top。方法：`padding-top:;`

4.父元素和第一个元素没有inline元素分隔。方法：加入一个内联元素，如一个`&nbsp;`
##margin-bottom重叠
1.父元素非块状格式化上下文元素。方法：父元素设置`overflow:hidden;`

2.父元素没有border-bottom。方法：`borer-bottom:;`

3.父元素没有padding-bottom。方法：`padding-bottom:;`

4.父元素和最后一个元素没有inline元素分隔。方法：加入一个内联元素，如一个`&nbsp;`

5.父元素没有height/min-height/max-height的高度限制。方法：这只高度。
##空block元素的margin重叠
解决方法参照margin-top
##使用列表等垂直布局
建议margin-top,margin-bottom都使用，因为当最后一个元素移除时，不会改变原来的布局。