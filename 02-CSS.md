## CSS
### 0.哪些属性可以继承
css默认会继承的属性主要有：
+ a.文本相关的属性：color、font-family、font-size、font-style、font-weight、letter-spacing、line-height、text-align、text-indent、text-transform、word-spacing
+ b.列表相关的属性：list-style-image、list-style-position、list-style-type、list-style

### 1.行内块与文字
如果一个行内块即inline-block的形式，后面是一行文字，最常见的是图片+文字的形式；
如果想要使得块与文字垂直对齐，可以让块元素使用vertical-align:middle,行内元素line-height等于height。

### 2.浮动的子div如何撑开父元素
有的时候父元素是个块，子div如果设置成float（绝对定位时），会脱离原来的文档流，如果父元素没有设置具体的高与宽，那么父元素就包含不了子元素，可以这样：

* 父元素使用overflow：hidden，zoom：1(不缩放，大小是原来的大小)
* 父元素也设置成float形式，可能还需要设置父元素的宽度
* 父元素下添加一个子元素，增加样式clear:both;

参考地址：[http://www.cnblogs.com/suntop/archive/2010/09/16/1828052.html](http://www.cnblogs.com/suntop/archive/2010/09/16/1828052.html)

### 3.position
+ 对元素使用绝对定位时，会改变元素的大小，主要还是对于块元素；此时如果想要块元素填充满父元素，设置宽度100%，高度100%即可。
+ position:absolute定位(top、left)从border开始定位，即使在padding值不为零的情况下。
+ position:absolute相对relative定位时，relative元素默认高度是0，因为absolute脱离了文档流；
+ position:absolute可以代替overflow:hidden来包含float:left元素；

### 4.多个元素，有float，div，span，如何垂直居中？
可以对多个元素的父元素使用绝对定位，然后垂直居中。（具体例子还没有试过）

### 5.line-height
+ line-height 属性设置行间的距离（行高）,是一个可以继承的值，不是直接继承，而是计算出来的line-height，如果父元素的line-height有单位(px、%)，那么继承的值则是换算后的一个具体的px级别的值：
```bash     
<div style="border:dashed 1px #0e0;line-height:150%;font-size:10px;">
    <p style="font-size:30px;">
         1232<br/>
    </p>
</div>
```    
上例p得到的是10px*150%=15px的行高      
(参考地址：[http://www.cnblogs.com/dolphinX/p/3236686.html](http://www.cnblogs.com/dolphinX/p/3236686.html))
+ 可能的值                                
  normal-----默认，设置合理的行间距                       
  number-----设置数字，此数字会与当前的字体尺寸相乘来设置行间距。相当于倍数                             
  length-----设置固定的行间距                                                
   %---------基于当前字体尺寸的百分比行间距                                
  inherit----规定应该从父元素继承line-height属性的值                                 
+ padding的大小对line-height没有影响，padding影响的是内容区

### 6.float
+ 运用float+width实现多列布局(*注意:行之间要使用clear清除浮动，避免多行出错*)。
+ 子元素使用float定位，父元素使用overflow:hidden来包含子元素
+ float定位时，比如float:left,相对内容区不会占据padding
+ 没有定义高度跟宽度时，float定位元素的高宽自适应(即正好包含元素为止)
### 7.background-color
+ background-color属性为元素设置背景色，会填充元素的内容、内边距和边框区域，扩展到元素边框的外边界(但是不包括外边距)；如果边框有透明部分会透过这些透明部分显示背景色。

### 8.vertical-align
+ vertical-align属性设置**行内元素**的垂直对齐方式，图片和文字一起用时可以对图片使用vertical-align:middle，从而达到对齐效果。
<table>
    <tr>
        <td>值</td>
        <td>描述</td>
    </tr>
    <tr>
        <td>baseline</td>
        <td>默认，元素放置在父元素的基线上</td>
    </tr>
    <tr>
        <td>sub</td>
        <td>垂直对齐文本的下标</td>
    </tr>
    <tr>
        <td>super</td>
        <td>垂直对齐文本的上标</td>
    </tr>
    <tr>
        <td>top</td>
        <td>把元素的顶端与行中最高元素的顶端对齐</td>
    </tr>
    <tr>
        <td>text-top</td>
        <td>把元素的顶端与父元素字体的顶端对齐</td>
    </tr>
    <tr>
        <td>bottom</td>
        <td>把元素的顶端与行中最低的元素的顶端对齐。</td>
    </tr>
    <tr>
        <td>text-bottom</td>
        <td>把元素的底端与父元素字体的底端对齐。</td>
    </tr>
    <tr>
        <td>length</td>
        <td></td>
    </tr>
    <tr>
        <td>%</td>
        <td>使用 "line-height" 属性的百分比值来排列此元素。允许使用负值。</td>
    </tr>
    <tr>
        <td>inherit</td>
        <td>规定应该从父元素继承 vertical-align 属性的值。</td>
    </tr>
</table>

## CSS3
### 1.nth-child 常见用法
首先说明，所有的主流浏览器都支持nth-child用法，除了IE8。nth-child默认从1开始，即nth-child(1)

* :nth-child(2)  表示选取第几个标签
* :nth-child(n+2)  表示选取大于等于2的标签
* :nth-child(-n+2) 表示选取小于等于2的标签
* :nth-child(2n)   表示选取偶数标签，或者even
* :nth-child(2n-1) 表示选取奇数标签，或者odd

参考地址：[http://www.daqianduan.com/3737.html](http://www.daqianduan.com/3737.html)
### 2.box-sizing
box-sizing属性允许您以特定的方式定义匹配某个区域的特定元素，Firefox支持替代的-moz-box-sizing。
<table>
    <tr>
        <th>值</th>
        <th>描述</th>
    </tr>
    <tr>
        <td>content-box</td>
        <td>高度和宽度分别应用到元素的内容框；在宽度和高度之外绘制元素的内边距和边距</td>
    </tr>
    <tr>
        <td>border-box</td>
        <td>元素设定的宽度和高度决定了元素的边框盒；通过从设定宽度和高度中分别减去边框和内边距才能得到内容的宽度和高度</td>
    </tr>
    <tr>
        <td>inherit</td>
        <td>规定应从父元素继承box-sizing</td>
    </tr>
</table>

### 3.@media
使用@media查询，可以针对不同的媒体类型定义不同的样式：                                                             
**@media screen(mediatype) and(not|only) (max-width: 300px){ 这里是样式}**
+ max-width表示当文档宽度不大于300像素时样式有效，多个max-width时最大宽度那个有效，即多个样式只用一个
+ min-width表示当文档宽度不小于XX像素时有效，多个min-width时会随着min-width值不同应用不同样式；
+ 多个max-width时只有一个生效，最后声明的那个会覆盖之前声明的
+ 多个min-width时会根据不同宽度显示不同样式

媒体类型(mediatype)
<table>
    <tr>
        <td>值</td>
        <td>描述</td>
    </tr>
     <tr>
        <td>all</td>
        <td>用于所有设备</td>
    </tr>
     <tr>
        <td>print</td>
        <td>用于打印机和打印预览</td>
    </tr>
     <tr>
        <td>screen</td>
        <td>用于电脑屏幕，平板电脑，只能手机</td>
    </tr>
     <tr>
        <td>speech</td>
        <td>应用于屏幕阅读器等发声设备</td>
    </tr>
</table>

媒体功能
<table>
    <tr>
        <td>值</td>
        <td>描述</td>
    </tr>
     <tr>
        <td>max-height</td>
        <td>定义输出设备中的页面最大可见区域高度</td>
    </tr>
     <tr>
        <td>max-width</td>
        <td>定义输出设备中的页面最大可见区域宽度</td>
    </tr>
     <tr>
        <td>min-height</td>
        <td>定义输出设备的页面最小可见区域高度</td>
    </tr>
     <tr>
        <td>min-width</td>
        <td>定义输出设备的页面最小可见区域宽度</td>
    </tr>
</table>

### 4.background-size
+ background-size 规定背景图片的尺寸，如果background-repeat:repeat，那么可能设置多个背景图片尺寸
+ background-size length(两个值:高度 宽度)|percentage(百分比:高度 宽度)|cover(扩展背景图到全部背景区域)|contain(把背景图像扩展至最大尺寸，以使其宽度和高度完全适应内容区域);

### 5.::before、:before区别
+ :是在css2之前已有的伪元素，::是css3中伪元素表示法，在css3中:表示伪类
+ ::before表示的行内元素，相当于span，只有设置成块元素才能使用width跟height

### 6.长方形下紧贴着小三角
如[作业5](https://yulei521.github.io/qunar-homework/task5/)中所示，右边长方形下面的三角形border宽度时长方形一半，如果长方形宽度100px，那么三角形border宽度50px；

```bash    

border: 50px solid transparent;
border-top: 20px solid red;
content: "";
position: absolute;
top: 100%;
```

因为三角形宽度是有2倍的border组成的，所以要想跟长方形一样长，需要长度的一半。
### 7.多个图形制作地址
+ 梯形、平行四边形、三角形、菱形，[http://www.manongjc.com/article/86.html](http://www.manongjc.com/article/86.html),[http://www.w3cplus.com/css/css-simple-shapes-cheat-sheet](http://www.w3cplus.com/css/css-simple-shapes-cheat-sheet)
+ html5+css3实现图片斜角切成直角梯形显示的源代码，[http://www.cuplayer.com/player/PlayerCode/Html5/2014/1008/1605.html](http://www.cuplayer.com/player/PlayerCode/Html5/2014/1008/1605.html)

### 8.transform:scale(x,y)
+ 对元素在水平、垂直方向进行缩放，目标元素必须是块，可以是scale(x,y)或者scale(0.9)表示x、y值一样，0.9表示缩小90%；
+ 如果目标元素有margin，那么在进行scale计算时会把margin包括在内一起缩放相应比例，padding也同样；
+ 对于使用scale缩放的块元素可以使用display:inline-block变成行内块元素，然后使用text-align:center水平居中；

### 9.box-shadow
```       
box-shadow: h-shadow v-shadow blur spread color inset;            
```              
+ box-shadow是给有具体高度、宽度的元素添加阴影，对于块元素如果没有宽度，添加阴影失败
+ 元素有了具体高度、宽度后，添加阴影是在现有的基础上扩展宽度、高度，所以父元素使用overflow:hidden时会把阴影隐藏，因为大于现有的高度
### 10.flex

### 11.grid
