# 新手专贴 #

本贴会指导你如何完成你的第一次Commit(代码提交)


## 代码分支管理 ##
代码分支管理是我们研发管理工作中一项非常重要的工作, 可以有效协调不同功能模块的并行开发，自从我使用了Git之后，我已经喜欢上了这样的分支管理方式，即使你的项目只有你一个人开发，我也非常建议采取这里建议的分支管理策略来完成你的开发.

### 我们采用的分支策略 ###
* 永久分支: 我们有两个永久分支: master, develop分别是主分支跟开发分支.
* 临时分支：我们的每个新功能的(feature-*)，Bug修复(fixbug-*)在开始的时候创建一个(建议:创建之后先发布到服务器)，直至功能开发完成，通过Github站点提交pull-request, 从对应的分支merge代码到develop, 并提交测试，测试完成之后，此分支任务完成，删除分支.

master分支的代码合并是在develop分支测试完成之后，再合并到master分支。



## Developer(开发人员) ##

### 我使用[Visual Studio 2015](https://github.com/ODotNet/MStack.MainSite/wiki/Use Visual Studio 2015 to Dev)(推荐) ###
推荐理由:
具有更好的Git代码管理支持

### 我使用[Visual Studio 2013](https://github.com/ODotNet/MStack.MainSite/wiki/Use Visual Studio 2013 to Dev) ###


