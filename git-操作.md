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
git pull 是 git fetch 和 git rebase 缩写