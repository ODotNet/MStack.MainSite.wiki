## Db创建与更新

Home Controller下面有DbUpdate Action，通过这个Action可以直接完成Db的初始化，默认情况下这个脚本只会列出来当前模型跟Db的差异更新脚本

`
create table UserClaim (
        Id VARCHAR(40) not null,
       UserId VARCHAR(40),
       ClaimType VARCHAR(128),
       ClaimValue VARCHAR(128),
       primary key (Id)
    );
`

在URL的后面加上?isrun=true, 执行之后即可完成脚本的更新

## Debug环境:
数据库位于杭州阿里云RDS, 刚好是因为空闲，开放出来大家用，调试速度也块.

## DEV环境:
数据库位于美国服务器上.

## PRD环境
数据库位于美国阿里云RDS.