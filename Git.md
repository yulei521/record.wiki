### 从github克隆代码
git clone 地址(github项目地址)，从远程服务器获取代码，origin(默认的)就是远程服务器(remote)的一个名字
### commit -id
在每次本地工作完成后，都会做一个git commit操作来保存当前工作到本地的repo(仓库)，此时会产生一个commit -id，这是唯一标识一个版本的序列号。在使用git push后，这个序列号还会同步到远程repo。
### git commit -am 与git commit -m区别
+ git commit -m 提交
+ git commit -am 将add和commit合并为一步(add 即 git add 增加当前子目录下所有更改过的文件至index)
### rebase和merge区别
都是可以合并分支，merge是合并的意思，rebase是复位基底的意思，merge操作相比rebase操作会生成一个新的节点。[图](http://blog.isming.me/2014/09/26/git-rebase-merge/)
+ 使用merge命令合并分支，解决完冲突后，执行git add \. 和git commit -m'fix conflict'。这时候会产生一个commit(只有在解决完冲突才会自动产生一个commit，如果想在没有冲突的情况下也自动生成一个commit，记录此次合并可以用：git merge --no-ff)
+ 使用rebase命令合并分支，解决完冲突，执行git add \. 和git rebase --continue，不会产生额外的commit。这样的好处是‘干净’，分支上不会有无意义的解决分支的commit。

### 分支操作
创建分支     git branch yulei(分支名)
       
当前分支     git branch  (查看本地分支， git branch -r 查看远程分支)

切换分支     git checkout yulei   (切换到yulei分支)

推送分支     git push origin yulei  (推送yulei分支代码到origin)

获取分支     git fetch origin master (获取master分支)

合并分支     git rebase origin/master (合并master分支)

### git pull
git pull 是　git fetch + git merge FETCH_HEAD 的缩写。所以，默认情况下，git pull就是先fetch，然后执行merge 操作，如果加–rebase 参数，就是使用git rebase 代替git merge。比如git pull --rebase，就是以rebase的方式合并分支。

### FETCH_HEAD
FETCH_HEAD指的是: 某个branch在服务器上的最新状态'。 每一个执行过fetch操作的项目'都会存在一个FETCH_HEAD列表, 这个列表保存在 .git/FETCH_HEAD 文件中, 其中每一行对应于远程服务器的一个分支。 当前分支指向的FETCH_HEAD, 就是这个文件第一行对应的那个分支。

一般来说, 存在两种情况:

+ 如果没有显式的指定远程分支, 则远程分支的master将作为默认的FETCH_HEAD
+ 如果指定了远程分支, 就将这个远程分支作为FETCH_HEAD

### git fetch origin branch1:branch2
+ 首先执行上面的fetch操作
+ 使用远程branch1分支在本地创建branch2(但不会切换到该分支), 如果本地不存在branch2分支, 则会自动创建一个新的branch2分支, 如果本地存在branch2分支, 并且是`fast forward', 则自动合并两个分支, 否则, 会阻止以上操作
+ git fetch origin  :branch2 等价于： git fetch origin master:branch2

### 参考资料
+ [http://www.cnblogs.com/xueweihan/p/5743327.html](http://www.cnblogs.com/xueweihan/p/5743327.html)
+ [http://blog.isming.me/2014/09/26/git-rebase-merge/](http://blog.isming.me/2014/09/26/git-rebase-merge/)