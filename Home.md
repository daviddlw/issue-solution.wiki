Welcome to the issue-solution wiki!

***

* 1. 首次创建项目git pull操作时显示错误: "fatal: No remote repository specified. Please, specify either a URL or a remote name from which new revisions should be fetched."
* 解决思路：首先git remote add origin <remote url>如果已经存在origin则调用git remote rm origin移除远程目录
* 然后想要直接使用git pull替换git pull <branch>则需要设定tracking跟踪和upstream配置（具体为git branch --set-upstream-to=origin/master）。如果初次迁入项目可能需要调用git fetch方法拉取远程分支，最后可以git push master到远程分支