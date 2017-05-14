How To Setup

# Environment
Apache2.4.25(Win664)  
PHP 7.1.0  
MySQL Ver 14.14  

# Setup Database for Windows
```
#mysqlにログイン
mysql -u root -p
Enter password: *********

#database作成
create database wpdb;

#全権限を持ったDBユーザーを作成
grant all on wpdb.* to 'wpadmin'@'localhost' identified by 'wpadmin'
```