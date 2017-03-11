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

### 9

