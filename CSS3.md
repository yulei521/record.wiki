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