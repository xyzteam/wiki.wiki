### Steps

* update logrotate config info to /etc/logrotate.d/nginx:

```
/var/log/nginx/*[rs].log {
 daily
 dateext
 dateformat %Y%m%d
 extension .log
 create
 rotate 60
 #compress
 #delaycompress
```
* update cron config info to /etc/crontab:

```
59 23 * * * root run-parts /etc/cron.daily
```

* test config file

```
logrotate -f /etc/logrotate.d/nginx
```

## misc

Ubuntu 12.04使用rsyslog作为日志服务，默认cron日志记录是关闭的，需要开启后才能用。 
打开/etc/rsyslog.d/50-default.conf，去掉注释`cron.* /var/log/cron.log`,然后重起rsyslog和cron服务.


## Refer:

* [怎么用logrotate管理分割nginx日志，并指定文件名格式](http://segmentfault.com/q/1010000000192965)
* [被遗忘的Logrotate](http://huoding.com/2013/04/21/246)