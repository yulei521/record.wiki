### 0、从github克隆代码
git clone 地址(github项目地址)
### 1、分支操作
创建分支     git branch yulei(分支名)
       
当前分支     git branch  (输出当前所在分支，输入master，说明说在分支是master)

切换分支     git checkout yulei   (切换到yulei分支)

推送分支     git push origin yulei  (推送yulei分支代码到origin)

获取分支     git fetch origin master (获取master分支)

合并分支     git rebase origin/master (合并master分支)

### 2、git pull
git pull 是　git fetch + git merge FETCH_HEAD 的缩写。所以，默认情况下，git pull就是先fetch，然后执行merge 操作，如果加–rebase 参数，就是使用git rebase 代替git merge。

引用自:[http://blog.isming.me/2014/09/26/git-rebase-merge/](http://blog.isming.me/2014/09/26/git-rebase-merge/)

### 3、FETCH_HEAD
FETCH_HEAD指的是: 某个branch在服务器上的最新状态'。 每一个执行过fetch操作的项目'都会存在一个FETCH_HEAD列表, 这个列表保存在 .git/FETCH_HEAD 文件中, 其中每一行对应于远程服务器的一个分支。 当前分支指向的FETCH_HEAD, 就是这个文件第一行对应的那个分支。