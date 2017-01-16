### 1.行内块与文字
如果一个行内块即inline-block的形式，后面是一行文字，最常见的是图片+文字的形式；
如果想要使得块与文字垂直对齐，可以让块元素使用vertical-align:middle,行内元素line-height等于height。

### 2.浮动的子div如何撑开父元素
有的时候父元素是个块，子div如果设置成float（绝对定位时），会脱离原来的文档流，如果父元素没有设置具体的高与宽，那么父元素就包含不了子元素，可以这样：

* 父元素使用overflow：hidden，zoom：1(不缩放，大小是原来的大小)
* 父元素也设置成float形式，可能还需要设置父元素的宽度
* 父元素下添加一个子元素，增加样式clear:both;

参考地址：[http://www.cnblogs.com/suntop/archive/2010/09/16/1828052.html](http://www.cnblogs.com/suntop/archive/2010/09/16/1828052.html)

### 3.position绝对定位会改变元素的大小
对元素使用绝对定位时，会改变元素的大小，主要还是对于块元素；此时如果想要块元素填充满父元素，设置宽度100%，高度100%即可。

### 4.nth-child 常见用法
首先说明，所有的主流浏览器都支持nth-child用法，除了IE8。nth-child默认从1开始，即nth-child(1)

* :nth-child(2)  表示选取第几个标签
* :nth-child(n+2)  表示选取大于等于2的标签
* :nth-child(-n+2) 表示选取小于等于2的标签
* :nth-child(2n)   表示选取偶数标签，或者even
* :nth-child(2n-1) 表示选取奇数标签，或者odd

参考地址：[http://www.daqianduan.com/3737.html](http://www.daqianduan.com/3737.html)

### 5.多个元素，有float，div，span，如何垂直居中？
可以对多个元素的父元素使用绝对定位，然后垂直居中。（具体例子还没有试过）

### 6.line-height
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

### 7.float
+ 运用float+width实现多列布局(*注意:行之间要使用clear清除浮动，避免多行出错*)。
+ 