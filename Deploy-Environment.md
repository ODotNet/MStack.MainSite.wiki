## 部署环境 ##
### 服务器系统环境 ###
目前部署在美国的一台阿里云服务器， 带宽为5M, 按流量计费(目前是@Duke独立承担), 所以大家别用什么软件大量压测.
* OS: Windows Server 2012 R2 英文版
* IIS: IIS 8.5

### 数据库环境 ###
* [数据库各环境说明](https://github.com/ODotNet/MStack.MainSite/wiki/Db-Create-and-Update)

### 发布环境 ###
发布通过安装在服务器上的Jenkins CI持续发布
* DEV环境: 每隔一分钟检测一次代码提交情况，如有更新则触发发布， 检测分支: develop
* PRD环境: 每隔一小时检测一次代码提交情况, 如有更新则触发发布， 检测分支: master