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

### 6.viewport使用
```       
<meta name="viewport"
    content="
        height = [pixel_value | device-height],
        width = [pixel_value | device-width ],
        initial-scale = float_value,
        minimum-scale = float_value,
        maximum-scale = float_value,
        user-scalable = [yes | no],
        target-densitydpi = [dpi_value | device-dpi | 
high-dpi | medium-dpi | low-dpi]
    "
```    

+ width 控制viewport的大小，可以指定的一个值或者特殊的值，如device-width为设备的宽度（单位为缩放为100%时的CSS的像素）。
+ height 和width相对应，指定高度
+ target-densitydpi 定义每英寸点的数量（dpi），有device-dpi-使用设备原本的dpi，high-dpi-使用hdpi作为目标dpi，那么中等像素密度和低像素密度设备相应减少；medium-dpi-使用mdpi作为目标dpi，高像素密度设备相应放大，像素密度设备相应缩小；low-dpi-使用mdpi作为目标dpi，中等像素密度和高像素密度设备相应放大
+ initial-scale 初始缩放，页面初始缩放程度，是一个浮点值，一般设置为1
+ maximum-scale 最大缩放值，即允许最大缩放的程度,浮点值
+ user-scalable 用户缩放程度，即用户是否能够改变页面缩放程度，允许的话设置为yes，反之为no，默认值是yes。如果设置为no，那么minimum-scale和maximum-scale都将被忽略。

例子：
```     
<meta name="viewport" content="width=device-width,user-scalable=no" />  
(设置屏幕宽度为设备宽度，禁止用户手动缩放)
```    