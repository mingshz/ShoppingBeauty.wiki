## 自动更新
staging现在锁定的git分支为master，远程分支master发生推送，staging服务器都将在5分钟内自动更新。（包括微信前端和管理后台）

可以通过访问 http://manager.staging.sb.lmjia.cn/_version 确定当前staging的版本。
## 微信公众号入口
可以搜索：名顺信息科技测试平台
## 后台管理入口
http://manager.staging.sb.lmjia.cn
## mysql数据库管理入口
http://mysqlAdmin.staging.sb.lmjia.cn
用户名和密码分别为sb,sb
## 如何方便地登录管理后台
1. 打开 http://manager.staging.sb.lmjia.cn  等待出现二维码界面；
1. 想下自己要登录哪个帐号(Login)，就拿到它的id；
1. 到 http://mysqlAdmin.staging.sb.lmjia.cn 执行语句:
```mysql
select MAX(`ID`) from `loginrequest`;
# 获取当前最新的登录请求ID
update `loginrequest` SET `login_ID`=targetId WHERE `ID` = 取到的LoginRequest MAXID
```
这个办法也可以帮助他人登录特定管理帐号。
## 服务器发生错误？
查看/var/sb_test/workingLogs/app.log
