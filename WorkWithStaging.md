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
首先确认需要登录的login ID

非常简单的在浏览器打开 http://manager.staging.sb.lmjia.cn/loginAs/{id} 即可完成登录。

## 服务器发生错误？
查看/var/sb_test/workingLogs/app.log
