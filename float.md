#深入理解float
##float历史
最初为了实现文本环绕效果
##float的破坏
float致使父元素高度塌陷
##清楚浮动带来的影响
`.clearfix:after{content:"";display:table;clear:both;}`应用在清楚浮动的父模块上。`clear:both/left/right;`
##float让元素block化，去空格化