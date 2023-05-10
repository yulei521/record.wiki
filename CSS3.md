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
