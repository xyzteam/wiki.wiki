## Enable remote connection

1. in "my.conf", comment the line "bind-address localhost", and restart mysql
2. in mysql client:

> GRANT ALL PRIVILEGES ON database_name.* TO 'remoter_name'@'192.168.1.3' IDENTIFIED BY 'remoter_password' WITH GRANT OPTION;  
> FLUSH   PRIVILEGES; 