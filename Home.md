# Github 军规

基本遵循[GitFlow]的规则，利用[Hubflow]工具来简化命令行步骤

### 开始 (Getting Started)

**1. 安装HubFlow**  
http://datasift.github.io/gitflow/TheHubFlowTools.html

**2. 安装gitflow-completion (安装后可用tab键自动补全branch名)**   
https://github.com/bobthecow/git-flow-completion

**3. 到git repository中初始化**
```sh
$ git hf init
```

### 开始一个新功能的开发 (Work on a Feature)

**1. 建立新的分支**
```sh
$ git checkout -b feature/<your initial>-<feature name>
```
> 例如: feature/jjh-add-wishlist   
> 如果是bugfix, branch命名以bugfix开始   
> 例如: bugfix/jjh-some-user-cannot-login

**2. 开发功能并测试**   


**3. 提交修改**   


```sh
$ git push origin <feature branch name>
```

**4.在github上创建pull request, 找人做代码审核（可跳过）**   

**5. 审核（或自审）通过后，清理提交记录**   
```sh
$ git checkout develop && git pull origin develop
$ git rebase -i develop
$ git push origin <feature branch name> -f
```
> 目标：将所有的commits整理成一个或者几个比较重要的commit，并确保新的代码会出现在develop分支现有代码之后，以保持提交历史的整洁性   
>
> 在这一步可能会出现conflicts, 需要人工解决

**6. 在github上merge pull request并删除分支**   

**7. 终结这个功能分支**   
```sh
$ git checkout develop && git pull origin develop && git branch -d <feature branch name>
```

### 发布 (Release a Version)

**1. 创建临时的release分支，并merge到master分支，然后删除release分支**
```sh
$ git hf update
$ git hf release start <version>
$ git hf release finish '<version>'
```

**2. 在Jenkins上发布**

### 提交补丁 (Work on a Hotfix)

**1. 创建hotfix分支**   
```sh
$ git hf update
$ git hf hotfix start <version>
```
**2. 修改代码、修复线上版本**
   
**3. 提交hotfix分支**   
```sh
$ git hf hotfix finish <version>
```

**4. 在Jenkins上发布**

### 参考资料
* [GitFlow Graph][3]
* [Using git-flow to automate your git branching workflow][1]  
* [Effective pull requests and other good practices for teams using github][2]

### Issues
* 如何禁止对master和develop分支的forced push

[GitFlow]:http://nvie.com/posts/a-successful-git-branching-model/
[Hubflow]:http://datasift.github.io/gitflow/index.html
[1]:http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/
[2]:http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/
[3]:http://nvie.com/files/Git-branching-model.pdf