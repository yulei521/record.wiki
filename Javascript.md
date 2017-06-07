### 1.空数组与length
对数组来讲，当数组不为空时，可以使用length判断数组长度；但是当数组为空时，使用length时会出现错误，这时是不存在length属性的。
### 2.innerHTML插入
innerHTML插入只可以是字符串，不能插入标签，可以把标签转换为字符串，比如：

```      
"<span class='red'>hello word2017/3/3</span>"
```          
对于字符串中双引号，可以加"\"

```     
"<span class=\"class\">1213</span>"
```      
  

### 3.序列化与非序列化
+ JSON.parse 将字符串变成对象
+ JSON.stringify 将对象变成字符串

### 4.浏览器滚筒条垂直滚动
火狐跟浏览器对于document.documentElement.scrollTop都支持，但是无论滚筒条在什么位置，返回值都是0，可以使用document.body.scrollTop替代，或者window.pageYoffset。

### 5.Date.parse()函数
Date.parse()中必须传递时间字符串参数，并且日期格式可以使用“/”或“-”作为分割符，但是使用“-”分隔符时，比如是“7-6-2008”这种格式时，在IE中可以正常解析，但是在ff中总是返回NaN，可以使用“/”来替代，replace(/\-/g, "/")。