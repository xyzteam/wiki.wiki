## Ubuntu basic
*  新建一个用户（尽量不用root账号） `useradd -m -s /bin/bash rbenv`, `passwd rbenv`
*  用新用户登录，配置基本的软件 `su root`, `apt-get install git-core`;
dpkg -l *j*  (List available packages)

## 更新apt源为aliyun

* apt sources文件为 `/etc/apt/sources.list`
* 把sources.list文件中的'http://archive.ubuntu.com/ubuntu' 全部替换为 'http://mirrors.aliyun.com/ubuntu', 推荐用vim编辑
* 更新apt索引文件：`sudo apt-get update`
* 然后就可以用aliyun的源来安装软件包了，例如 `sudo apt-get install git-core vim`

## Server installation
* basic tools

  * git
  * vim
  * tmux (optional)
  * vsftpd (need to change configuration to enable write permission)
  * libssl-dev (for ruby 2.0.0+)
  * mysql, nginx
  * unicorn ( only for production server)


* runtime
  
  * rbenv ruby2.0.0+
  * nodejs 0.10.28+

* http server:nginx ( can use rails without nginx also)
* app server: unicorn (production env only)
* db server:  mysql-server (5.5+)
              libmysql-ruby, lirbmysqlclient-dev


## rbenv basic
* 安装开发工具和开发库
`sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev`
* [rbenv guide](https://ruby-china.org/wiki/rbenv-guide)

## deploy project
* 前提条件：安装bundler gem包：`gem install bundler` 
* 图片裁减imagemagick包：`sudo apt-get install imagemagick libmagickwand-dev`
* 克隆代码：

   * create home\.ssh folder, upload ssh config file and private key ( ask administrator ) /home/rbenv/.ssh with user rbenv
   * remove rwx permission for files under home\.ssh (chmod 400 *) with user rbenv
   * create folder /var/www/ with root mkdir /var/www
   * chown www to user xyzteam  with root
   * run git clone gitbox:elife /var/www  with rbenv

* 检出所用分支：`git checkout <branch name>`
git get source according tag. (v1.0beta) 
git tag l
git checkout b ***
* 安装项目所需的gem：Go to project folder, run `bundle install`
* 修改配置文件，如数据库名和链接信息：change the "secret.xml" and "database.xml" at "config" folder
* 在development or production环境下建表：
  RAILS_ENV=development bundle exec rake db:create
or
 `RAILS_ENV=production bundle exec rake db:create`
other commands:
 `RAILS_ENV=production bundle exec rake db:migrate`
rake assets:precompile
* 启动测试服务器：`RAILS_ENV=production bundle exec rails s`
* Allow port: 80, 22(ssh,sftp)

## Config nginx and unicorn
* nginx: copy config
   `sudo cp /var/www/elife/config/linux/nginx.conf /etc/nginx/nginx.conf`
   `sudo chown root /etc/nginx/nginx.conf`

* unicorn: copy config.
  `sudo cp /var/www/elife/config/linux/unicorn /etc/init.d/unicorn`
  `sudo chown root /etc/init.d/unicorn`

请查看上面的 nginx.conf和unicorn文件，注意文件路径和用户是否需要修改。默认部署用户是xyzteam， 默认部署路径是/var/www/elife。

## Start the nginx and unicorn service

* compile asset files: `cd /var/www/elife &&  . u-compile-assets.sh`
* start unicorn service: `cd /var/www/elife &&  . u-server-restart.sh`
* restrat nginx and mysql: `sudo service nginx restart && sudo service mysql restart`


## 诊断和日志文件

* nginx: /var/log/ngnix/*.log
* unicorn: /var/www/elife/log/*.log
* mysql: /var/log/mysql/*.log

## 备份和恢复脚本

* backup： `. /var/www/elife/config/backup.sh`
* restore: `. /var/www/elife/config/restore.sh`

备份默认上传到xyzteam.com的ftp上面， 备份数据库是ssd_production.
mysql使用的mysqldump命令进行的冷备份.
这两个都是bash脚本，自己可以定制。

------------------------------------

reference url:
https://github.com/ruby-china/ruby-china/wiki/Ubuntu-12.04-%E4%B8%8A%E4%BD%BF%E7%94%A8-Nginx-Passenger-%E9%83%A8%E7%BD%B2-Ruby-on-Rails

Unicorn Deploy Reference:

* http://www.libuchao.com/2014/01/13/deploy-ruby-on-rails-with-nginx-and-unicorn
* https://gist.github.com/keikubo/2129714
* https://ruby-china.org/topics/471
* http://lanvige.github.io/2014/02/20/config-unicorn-with-nginx-for-rails-deploy/

[dotfiles reference](https://github.com/robinshi007/dotfiles)