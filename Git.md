## 在windows上配置git

1. 下载 "git_for_xyz.zip"，解压到本地目录
2. 进入本地目录"git_for_xyz/git"，运行`cmd.bat`
3. 测试git版本,在刚才打开的命令提示符下运行`git --version`，看是否显示版本.
4. 更改git配置文件中的user.name和user.email。（注意，默认是我的名字和电子邮件,请改成自己的)
5. 修改配置:  `git config --global user.name <your name>`和`git config --global user.email <your email>`
6. 查看更改好的配置`git config user.name`和 `git config user.email`。

## 克隆测试库
1. 进入本地目录"git_for_xyz/git"，运行cmd.bat
2. 在刚才打开的命令提示符下运行"git clone gitbox:test"
3. 如果看到"100%"和"done"的字样，说明已经配置成功

## gitweb界面

1. 为方便网络上查看项目的进度，大家可以查看http://www.xyzteam.com/gitweb/
2. 目前gitweb仅用于查看，没有权限设置（我会加入http basic auth，目前没有配通）

## git分支规则

1. "develop"为团队的主分支,暂时由我来负责合并各位的分支到这个分支（注意，git默认的分支为"master"。）
2. 请各位为自己创建一个分支.例如我的分支"robin"。用于自己的主分支。如果要测试，请先创建以自己名称为前缀的分支名，如"robin-test".
3. 常用命令(把robin改成自己的分支名)

``

    git clone gitbox:test          #克隆远程代码库
    git branch                     #查看所有本地分支（当前所在分支前面有"*"标志)
    git branch -r                  #查看所有远程分支
    git checkout robin             #进入robin分支,如果没有robin分支，请用"git checkout -b robin"
    git checkout -b topic robin    # create local topic with branch
    git fetch origin develop       #把远程代码库origin分支develop上的拉回到本地origin/develop分支
    git merge origin/develop       #把origin/develop分支上的更新合并到当前本地分支.
    git status                     #查看工作目录的修改状态
    git diff                       #查看diff
    git add .                      #把修改添加到索引区（又称暂存区）
    git diff --cached              #查看索引区的diff
    git commit -m "your message"   #提交代码到当前分支并填写提交的message
    git remote                     #查看远程主机
    git remote show origin         #查看远程主机origin的具体信息
    git push origin robin:robin    #把当前本地分支robin提交到远程代码库origin的robin分支上

    git checkout -b robin          #创建并进入robin分支
    git branch --set-upstream robin origin/robin  #建立tracking, robin => origin/robin
    git fetch origin develop       #把远程代码库origin分支develop上的拉回到本地origin/develop分支
    git merge origin/develop       #把origin/develop分支上的更新合并到当前本地分支.

## Commit changes
    git add .
    git commit
    git push origin <branch name>

## Git server
配置gitolite的文档
https://www.digitalocean.com/community/tutorials/how-to-use-gitolite-to-control-access-to-a-git-server-on-an-ubuntu-12-04-vps
http://blog.countableset.ch/2012/04/29/ubuntu-12-dot-04-installing-gitolite-and-gitweb/



## 学习资料

* [Git远程操作详解](http://www.ruanyifeng.com/blog/2014/06/git_remote.html)
		