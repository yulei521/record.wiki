### viewport使用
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