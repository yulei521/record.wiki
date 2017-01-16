安装hexo需要首先安装node与npm，具体如下：
#### 1.安装node
最好从官网直接下载源码([https://nodejs.org/en/download/](https://nodejs.org/en/download/))，然后使用

./configure 

make 

sudo make install

指令进行安装，直接使用apt-get安装版本一般比较低，或者不成功。

参考地址：http://jingyan.baidu.com/article/72ee561a533c55e16138dfef.html

(通过在命令行输入node查看是否安装成功)
#### 2.安装npm
sudo apt-get install npm
#### 3.利用npm安装hexo
sudo npm install --unsafe-perm --verbose -g hexo
#### 4.安装Remarkable编辑器
Remarkable编辑器支持在ubantu下编辑markdown文件
+ 4.1 下载安装包 http://remarkableapp.github.io/linux/download.html                                              
  安装： dpkg -i remarkable_1.62_all.deb
+ 4.2 补上依赖项：sudo apt-get install -f
+ 4.3 运行：remarkable &

参考地址:[http://blog.csdn.net/gw569453350game/article/details/50403945](http://blog.csdn.net/gw569453350game/article/details/50403945)