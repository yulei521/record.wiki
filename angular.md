### 1.ng-href值的问题
好像老是混淆ng-href="{{值}}"（或者{{'/path' + 值 + 'value=' + 值}}）跟ng-href="/path/{{值}}"；

其实这样理解就好了，对于前一种，可以是一个拼接的字符串，比如 ‘/path’+值；还可以是一个具体的值，没有字符串拼接。
对于第二种的话，因为已经有字符串了，所以只是具体的值。

### 2.ng-show、ng-if
ng-show(或者ng-hide)相当于css中的显示或隐藏，即display:none隐藏，display:block显示；                                       
ng-if相当于删除或者新增加节点或者元素，当ng-if值为false时，这个DOM元素会被移除，当ng-if值为true时，会被重新插入DOM，将会是新的状态，而不是原来的状态。

### 3.$location.search()
$location.search()的输出不是一个包含值的对象；

地址栏中http://127.0.0.1:9999/#/home?type=register中$location.search()输出的不是{"type":"register"}

$location.search().type值为undefined;