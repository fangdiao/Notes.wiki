###知识点
1. 同一个对象的多个操作，建议每行写一个操作
2. DOM对象，JQ对象不能混用。可以将JQ对象转化为DOM对象，代码如下

`var $sr = $("#sr");`

`var sr = $sr[0];`

或者

`var $sr = $("#sr");`

`var sr = $sr.grt(0);`
3. jQ和其他库冲突解决办法，`jQuery.noConflict();`，此函数将$回给其他库使用，jQ定义匿名函数`(function($){...});`中使用$()方法。
4. 