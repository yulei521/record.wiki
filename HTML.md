### 1.插入ico
```         
<link rel="shortcut icon" href="static/favicon.ico" />         
```
### 2.input提示框
如果input输入有提示框，可以使用autocomplate="off"来关闭

### 3.img src属性是否加"/"的问题
比如"/cp/a.png"和"cp/a.png"有什么区别！？
+ "/cp/a.png"指相对路径，cp前的"/"会获取当前路径(比如www.xx.com)，然后组合成一个完整的路径(就是www.xx.com/cp/a.png)去定位资源
+ "cp/a.png"是指绝对路径，直接上cp/a.png去定位资源
+ href链接是否加"/"是同样的区别

参考地址：[http://www.cnblogs.com/jiechn/p/3989009.html](http://www.cnblogs.com/jiechn/p/3989009.html)
### 4.src与href
+ src表示来源地址，在img、script元素上。src的内容，是页面必不可少的一部分，是引入。
+ href表示超文本引用，在link和a元素上使用。href的内容，是与该页面有关联，是引用。

参考地址[https://zhidao.baidu.com/question/583316301.html](https://zhidao.baidu.com/question/583316301.html)

### 5.div包含img时
div内包含img图片，如果div没有设定宽度高度，那么div实际的高宽会比img大一些。

