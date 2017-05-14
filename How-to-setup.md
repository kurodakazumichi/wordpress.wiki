How To Setup

# Environment
Apache2.4.25(Win664)  
PHP 7.1.0  
MySQL Ver 14.14  

# Setup Database for Windows
- mysqlにログイン パスワード求められたら入れる。
```
mysql -u root -p
```

- database作成
```
create database wpdb;
```

- 全権限を持ったDBユーザーを作成
```
grant all on wpdb.* to 'wpadmin'@'localhost' identified by 'wpadmin'
```

# Setup Database for Cloud9

- mysqlを起動

```
mysql－ctl start
```

- mysqlにログイン
```
mysql-ctl cli
```

- database作成
```
create database wpdb;
```

- 全権限を持ったDBユーザーを作成
```
grant all on wpdb.* to 'wpadmin'@'localhost' identified by 'wpadmin'
```

- mysqlから抜ける
```
\q
```

- mysqlを停止する
```
mysql-ctl stop
```
