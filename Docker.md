## Install Docker
* Docker Offcial site http://www.docker.com/
* Installation guide on ubuntu  https://docs.docker.com/installation/ubuntulinux/
* User guide http://docs.docker.com/userguide/ 

Tips
* Create a user to install docker;
useradd -m -s /bin/bash rbenv, passwd rbenv;
* Need run "wget -qO- https://get.docker.com/ | sh" some times to connect the server.
* Need to add current user into docker group;
usermod -aG docker <your-user-name>;

##Download Ubuntu image and create ssh image
* Create ssh image on Ubuntu https://docs.docker.com/examples/running_ssh_service/

Tips
* Default password of root is: screencast
* Learn images  http://docs.docker.com/userguide/dockerimages/
* Lean containers http://docs.docker.com/userguide/usingdocker/

##SSH to the new server
* Start server:  docker run -d -p 11022:22 -p 11080:80 --name ssh2 yejunhot/ubuntu_ssh:v2
* use the passport and user in steps before
* save and load running container
http://www.jamescoyle.net/how-to/1512-export-and-import-a-docker-image-between-nodes