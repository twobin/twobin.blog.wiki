# Git操作

>git步骤：

>``git checkout develop`` => ``git pull origin develop``

>``git checkout refactor/live`` => ``git rebase develop``

>``git checkout develop`` => ``git merge --ff-only refactor/live`` => ``git push origin develop``

>``sh ~/test.sh``

##二、发布预发版本
###1.  更新合并代码
>切换至develop分支；如果master有更新，需要在本地更新合并，如果发现有冲突，则解决冲突删除冗余；将修改后代码进行添加和提交到远程分支，如果有Warning，则根据提示进行修改；

>git步骤：

>``git checkout develop``

>``git checkout master`` => ``git pull`` => ``git checkout develop`` => ``git merge master`` => ``git status``

>``rm build/js/shop/app.js``

>``deer build`` => ``git status`` => ``git add .`` => ``git commit -m 'deploy 4.1.0'`` => ``git push origin develop``

###2.   提交远程分支／标签
>创建预发分支，并提交至远程预发分支；创建预发标签，并提交至远程预发标签；

>git步骤：

>``git branch daily/4.1.0`` => ``git push origin daily/4.1.0``

>``git tag publish/4.1.0`` => ``git push origin publish/4.1.0``

###3.   发布 daily 版本
当需要集中测试时，将所有的代码 merge 到 test 分支。

```js
git checkout develop
git pull origin develop # 确保 develop 代码是最新的
git checkout -b test    # 基于 develop 分支创建 test 分支，如果已有 test 分支则无需 -b 参数
git merge feature/A     # 也可能是 git merge origin/feature/A
git merge feature/B
git merge feature/C
```

tnpm install # build 之前安装一下依赖是好习惯

``deer build``

把所有 build 好的文件 commit

``git add -A``

``git commit -m "test"``  # 这里的 commit message 随便写，反正最后不会合并进主干的

然后到了关键的步骤

```js
git push --delete origin daily/9.9.9  # 尝试删除远程的 daily/9.9.9 分支
git branch -D daily/9.9.9             # 尝试删除本地的 daily/9.9.9 分支
git branch daily/9.9.9                # 基于当前分支新建 daily/9.9.9 分支
git push origin daily/9.9.9           # 将当前 daily/9.9.9 分支 push 到远程
```

###3.  Diamond Ops预发
>在DIamond Ops预发环境上修改对应的预发版本信息，如``ctxXiteStyleVer=4.1.0``，即可成功发布预发版本。

##三、提交126测试版本
###1.  发到126测试环境
>查看是否有126权限，``ssh twobin.lbb@10.101.93.126``
>打开``vi ~/.zshrc``，将配置地址添加进去，配置如下：

>``alias deployopbda="scp -r /Users/twobin/alidata/op-bda/watch test:/www/op-bda.tbcdn.cn;"``

>即可通过执行``deployopbda``命令，将本地代码发布到126测试环境

###也可只单独发送某个文件夹的代码至126测试环境

>单独发送trade文件夹中的代码至126

>``scp -r watch/js/trade test:/www/op-bda.tbcdn.cn/watch/js/``
>``scp -r watch/css/trade test:/www/op-bda.tbcdn.cn/watch/css/``

>可通过``control + r``快速执行该命令

###2.  更新126测试机权限
>登录126测试机 － 进入www目录 － 切换权限至777 － 输入域密码 － 获取权限即可发布代码至126

``ssh twobin.lbb@10.101.93.126`` - ``cd /www`` - ``sudo chmod -R 777 op-bda.tbcdn.cn`` - ``password for twobin.lbb`` - ``deployopbda``

###3. 解决126测试机上的跨域问题

拷贝 `cors-nginx.conf` 这个文件至目录 `/etc/nginx/conf.d/`，重启 `/etc/init.d/nginx` 即可。

``ssh twobin.lbb@10.101.93.126`` - `cd /home/shaoyin.ssy/` - `sudo cp cors-nginx.conf /etc/nginx/conf.d/` - `sudo /etc/init.d/nginx restart`

##四、跨域问题

###1.  配置chrome，关闭跨域
>配置文件，保存至 `~/.zshrc` 或 ``~/.bash_profile``

``open -n /Applications/Google\ Chrome.app --args --disable-web-security``

>执行该文件，关闭chrome跨域

``source ~/.zshrc`` 或 ``source ~/.bash_profile``

##五、常见问题与错误
>(1)当要push代码到git时，出现提示error:failed to push some refs to

问题（Non-fast-forward）的出现原因在于：git仓库中已经有一部分代码，所以它不允许你直接把你的代码覆盖上去

解决：强推，即利用强覆盖方式用你本地的代码替代git仓库内的内容，``git push -f``；

解决：先把git的东西fetch到你本地然后merge后再push，``$ git fetch``和``$ git merge``等价于``$ git pull``；

问题：上面出现的 [branch "master"]是需要明确(.git/config)，这等于告诉git两件事：当你处于master branch, 默认的remote就是origin；当你在master branch上使用git pull时，没有指定remote和branch，那么git就会采用默认的remote（也就是origin）来merge在master branch上所有的改变；

如果不想或者不会编辑config文件的话，可以在bush上输入如下命令行：``$ git config branch.master.remote origin``，``$ git config branch.master.merge refs/heads/master``，再重新``git pull``，最后``git push``。

>(2)ebda 里 link ebase 后会出现两个 react，处理方法：webpack 里面 react alias 一下，然后写 require.resolve 到同一个地址。

>(3)代码里无法加断点是因为使用了 cheap-module-eval-source-map  ，改为 inline-source-map 就可以了。

##六、删除commit、删除push

###Using Cherry Pick

Step 1: `git log` Find the commit before the commit you want to remove.

Step 2: `git checkout <commit hash>` Checkout that commit.

Step 3: `git checkout -b <new branch>` Make a new branch using your current checkout commit.

Step 4: `git cherry-pick <commit hash>` Now you need to add the commit after the removed commit.

Step 5: Now repeat Step 4 for all other commits you want to keep.

Step 6: Once all commits have been added to your new branch and have been commited. Check that everything is in the correct state and working as intended. Double check everything has been commited: `git status`

Step 7: Switch to your broken branch `git checkout <broken branch>`

Step 8: Now perform a hard reset on the broken branch to the commit prior to the one your want to remove `git reset --hard <commit hash>`

Step 9: Merge your fixed branch into this branch `git merge <branch name>`

Step 10: Push the merged changes back to origin. WARNING: This will overwrite the remote repo! `git push --force origin <branch name>`

You can do the process without creating a new branch by replacing Step 2 & 3 with Step 8 then not carry out Step 7 & 9.

如图：commit 2、commit 4 需要删除，首先 `git checkout` 至 commit 1，`git checkout -b repair` 新建 repair 分支，`git cherry-pick commit 3` 挑选出需要保留的 commit，`git checkout <broken branch>` 切换回原分支，`git reset --hard <commit hash>` reset 到不需要删除的最近的 commit，`git merge <branch name>` 将修改后的分支合并进去，`git push --force origin <branch name>` 强制 push 到远程分支。

![git cherry pick](http://ww2.sinaimg.cn/mw690/61ff3868gw1eyj2yag16xj20co0bjq45.jpg)

###Example

Say we want to remove commits 2 & 4 from the repo.

`git checkout b3d92c5` -> Checkout the last usable commit.

`git checkout -b repair` -> Create a new branch to work on.

`git cherry-pick 77b9b82` -> Run through commit 3.

`git cherry-pick 2c6a45b` -> Run through commit 1.

`git checkout master` -> Checkout master.

`git reset --hard b3d92c5` -> Reset master to last usable commit.

`git merge repair` -> Merge our new branch onto master.

`git push --hard origin master` -> Push master to the remote repo.

##七、git 命令集合

1.  ``git stash`` => ``git stash pop``

2.  ``tnpm install @ali/deer`` 更新deer

3.  git reset develop -- dist/

4.  ``git add -u`` 添加文件（不包括untrack文件）

5.  ``git branch -d(-D) feature/item`` 删除（强制删除）分支 ``git push origin --delete <branchName>`` 删除远程分支

6.  ``git reflog feature/tradeBrand`` 查看该分支的操作详情

7.  ``tnpm install react-lazyload --save`` 添加新模块，即可添加至package.json

8.  ``git checkout develop -- build`` 将当前分支的 build 与 develop 同步，注意：不要将分支的 build 提交到 develop，可以针对但前分支再另外拉一个分支进行 build，保证当前分支不污染 build

9.  ``git reflog`` 命令可以对git误操作进行数据恢复。如不小心用 ``git commit --amend`` 当成 ``git commit`` 覆盖当前的 commit，或不小心把当前的 commit 给搞没了 ``reset --hard``，都可以通过 ``git reflog`` 恢复，git 记录每次修改 HEAD 的操作，``git reflog / git log -g `` 可以查看所有的历史操作记录，通过 ``git reset`` 命令进行恢复

###本地分支常用

git br -m feature/a feature/b  >>分支重命名

git reset -- files  >>从History取文件到Stage

git checkout -- files >>从再从Stage取文件到WD（working Directory的简称）

git checkout HEAD --files >>从最近一次提交的History中获取文件到WD（若把HEAD换成版本号或者分支，则可以从这些地方取文件）

git status >>查看WD中的文件与History与Stage的关系状态

git add >>把目标文件放入到stage中，把未跟踪的文件标记为跟踪，还能用于merge时把冲突的文件标记为已解决状态。

git diff >>查看WD与Stage中某些文件的区别

git diff --cached >>查看Stage与History中某些文件的区别

git checkout xxxxxx >>转换版本号

gir rm files >>从WD移出某文件，如该文件已保存至stage可以使用-f参数

git rm --cached files >>从stage把文件移除，但仍保存至WD

git checkout -b xxx>>新建xxx分支 (未加参数b的建立，则不切换到该分支去）

mv file01 file02 >>把file01改名至file02

git commit --amend >>覆盖最新的提交

git merge branch >>在当前分支合并某个branch，如果是fast forward可以用git branch -d branch 删除被合并的分支

git branch >> 查看当前的所有分支，git branch -v 查看分支最后一个提交对象commit信息

git branch --merged >>可以看哪些分支被merge进了当前分支（也就是说哪些分支是当前分支的上游）

git branch --no-merged >>查看当前分支尚未被合并的工作

###远程分支常用

git push origin --delete <branchName> >> 删除远程分支

git push origin --delete tag <tagname> >> 删除 tag

git clone xxxx >>从远程库下载数据到本地git库

git fetch origin >>从远程库更新分支到本地库

git remote add name url >>从某个url获取某地址的更新，并将之命名为name

git remote rm name >>删除分支

git checkout -b branch origin/branch >>创建一个跟踪分支在远程分支origin/branch下，跟踪分支是一种和远程分支有直接联系的本地分支。在跟踪分支里输入git push，Git 会自行推断应该向哪个服务器的哪个分支推送数据。反过来，在这些分支里运行 git pull 会获取所有远程索引，并把它们的数据都合并到本地分支中来。

git push [远程名] [本地分支]:[远程分支] >> 将本地分支添加到远程分支中去

git push [远程名] :[远程分支] >>删除服务器上的远程分支，因为本地分支是空白，所以到推送到远程就是0了。

git pull [远程名] :[远程分支] >>把远程分支上的分支拉到当前分支

![git workflow](http://ww3.sinaimg.cn/mw690/61ff3868gw1eyisv5vgojj20je08xmxs.jpg)

git blame -- /Users/twobin/alidata/op-admin/src/components/shared/GroupPicker.js [路径] 查看该代码提交记录

###快捷操作

alias mba="cd ~/workspace/e-sycm/op-mba"

alias emba="cd ~/workspace/e-sycm/op-emba"

alias ebda="cd ~/workspace/e-sycm/op-ebda"

alias ebase="cd ~/workspace/e-sycm/op-ebase"

alias dsm="cd ~/workspace/op-dsm"

alias portal="cd ~/workspace/op-portal"

alias base="cd ~/workspace/op-base"

alias oneui="cd ~/workspace/oneui"

alias os="cd ~/workspace/oneservice"

alias osbc="cd ~/workspace/oneservice-bc"

alias wiki="cd ~/workspace/fe-docs"

alias eaddPage="~/eaddPage/eaddPage.sh"

alias eaddCard="~/eaddPage/eaddCard.sh"

alias mhosts="subl /etc/apache2/extra/httpd-vhosts.conf"

alias mzs="subl ~/.zshrc"

alias localip="ipconfig getifaddr en0"

alias szs="source ~/.zshrc"

alias gst="git status"

alias gco="git checkout"

alias gbr="git branch"

alias gpl="git pull"

alias gps="git push"

alias gcm="git commit"

alias ..="cd .."

alias ..2="cd ../.."

alias ..3="cd ../../.."

alias ..4="cd ../../../.."

alias ..5="cd ../../../../.."

###使用 github 帐号

git config --local user.name twobin

git config --local user.email twobin@live.com

git config --local --list
