## Install Docker
* Docker Offcial site http://www.docker.com/
* Installation guide on ubuntu  https://docs.docker.com/installation/ubuntulinux/
Tips
* Create a user to install docker;
useradd -m -s /bin/bash rbenv, passwd rbenv;
* Need run "wget -qO- https://get.docker.com/ | sh" some times to connect the server.
* Need to add current user into docker group;
usermod -aG docker <your-user-name>;

## Use Docker
* User Guide http://docs.docker.com/userguide/ 
* Create supervisor + ssh image on Ubuntu 
https://docs.docker.com/examples/running_ssh_service/

Tips
* Default password of root is: screencast or root123
* Learn images  http://docs.docker.com/userguide/dockerimages/
* Lean containers http://docs.docker.com/userguide/usingdocker/

## Start servers
* Start server:  
  * docker run -d -p 20022:22 -p 23306:3306 --name db -v /data supervisord
  * docker run -d -p 30022:22 -p 30080:80 -p 33000:3000 --name rails --link db:db supervisord

  * docker run -d -p 10022:22 -p 10080:80 -p 13000:3000 -p 13306:3306 --name ssh2 yejunhot/ubuntu_ssh:v2
* Stop server: docker stop ****
* Commit image: docker commit *** mynewimage:v**
* 在节点之间导出和导入 DOCKER 镜像 http://www.tuicool.com/articles/emYVRzv
* Docker终极指南：为什么Docker能做这么多事(1) http://www.d1net.com/cloud/tech/328470.html

## Login the new server
* use the passport and user in steps before

## Tips
Fix locale issue:  http://www.2cto.com/os/201303/198073.html
Start unicorn issue: rm /tmp/sockets/*


