鉴于我们存储的ID是自增长ID；但是微信那端可不认可。

所以我们需要在数据库系统被重置之后，强行更换自增长开始ID 
```mysql
ALTER TABLE `rechargeorder` AUTO_INCREMENT = 100;
```