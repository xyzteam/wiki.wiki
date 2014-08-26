##server installation
* basic tools

  * git
  * vim
  * tmux (optional)
  * vsftpd
  * libssl-dev (for ruby 2.0.0+)


* runtime
  
  * rbenv ruby2.0.0+
  * nodejs 0.10.28+

* http server:nginx
* app server: unicorn (production env only)
* db server:  mysql-server (5.5+)
              libmysql-ruby, lirbmysqlclient-dev



## Configure ruby & rails & mysql & project
reference url:
https://github.com/ruby-china/ruby-china/wiki/Ubuntu-12.04-%E4%B8%8A%E4%BD%BF%E7%94%A8-Nginx-Passenger-%E9%83%A8%E7%BD%B2-Ruby-on-Rails

Difference between the url and actual server:
rvm<=> rbenv, Passenger <=> Unicorn, Postgresql <=> Mysql

## rbenv basic
* [rbenv install and system wide](https://gist.github.com/jnx/1256593)
* [rbenv guide](https://ruby-china.org/wiki/rbenv-guide)

## installing shells reference
* [dotfiles reference](https://github.com/robinshi007/dotfiles)

## deploy project

* `gem install bundler` at first
* `git clone http://<project/code.git>` and checkout the right branch
* Go to project folder, run `bundle install`
* change the "secret.xml" and "database.xml" at "config" folder
* start the server by `bundle exec rails s`
