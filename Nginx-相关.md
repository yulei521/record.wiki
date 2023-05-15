### Nginx location 和 proxy_pass路径配置详解 

序号 | 访问URL | location配置 | proxy_pass配置 | 后端接收的请求 | 备注
-- | -- | -- | -- | -- | --
1 | test.com/user/test.html | /user/ | http://test1/ | /test.html |  
2 | test.com/user/test.html | /user/ | http://test1 | /user/test.html |  
3 | test.com/user/test.html | /user | http://test1 | /user/test.html |  
4 | test.com/user/test.html | /user | http://test1/ | //test.html |  
5 | test.com/user/test.html | /user/ | http://test1/haha/ | /haha/test.html |  
6 | test.com/user/test.html | /user/ | http://test1/haha | /hahatest.html |  

参考文档：https://www.cnblogs.com/operationhome/p/15212801.html
