## Linux性能和安全

1. 关闭无用的服务(chkconfig)： 我只保留messagebus,  network, rsyslog,udev-post,sshd，iptables服务，其他全部关闭
2. 修改开机会执行的/etc/rc.d/rc.local文件
3. 修改root密码passwd
4. 创建一个普通用户(useradd),设置密码
5. 修改ssh的端口，禁止root用户登录ssh，(没重启服务没断开不会影响这次连接) 
6. 安装vsftpd，修改vsftpd端口，vsftpd配置允许本地用户登录(不包括root，简单为上),开启pasv模式,设置pasv端口。
7. 配置iptables防火墙，默认禁止所有INPUT,FORWARD端口，允许INPUT的80端口，vftp端口,ssh端口访问。
8. 如果你有安装apache,将apache默认端口修改成非80端口，例如17189端口，然后在iptables配置里将17189端口转发到80端口上。（因为非root用户是没有权限开启80端口的，这样能解决这个问题）
9. 设置swap，大小是物理内存*1.5的原则，swap一般都是使用空间都是0基本用不到，但是要留在防止内存不够用服务器会挂了。

10. 将项目代码文件夹设置成只读只执行，也是5。命令是chmod -R 500 <目录>。要设置里面所有的哦~
11. 将apache中日志文件夹,临时文件夹和上传文件夹设置为读写的权限，其他文件夹只能读取和执行(浏览目录)
12. 然后将文件夹所有者修改成普通用户（chown）
13. su到普通用户，用普通用户来启动apache



参考:

*[ECS安全优化之路Linux](http://bbs.aliyun.com/read/163473.html)