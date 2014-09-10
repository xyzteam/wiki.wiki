### Steps
1. update logrotate config info to /etc/logrotate.d/nginx:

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
2. update cron config info to /etc/crontab:

```
59 23 * * * root run-parts /etc/cron.daily
```




## Refer:

* [怎么用logrotate管理分割nginx日志，并指定文件名格式](http://segmentfault.com/q/1010000000192965)
* [被遗忘的Logrotate](http://huoding.com/2013/04/21/246)