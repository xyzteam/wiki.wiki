# Install Docker
* Docker Offcial site http://www.docker.com/
* Installation guide on ubuntu  https://docs.docker.com/installation/ubuntulinux/

Tips
1, Create a user to install docker;
useradd -m -s /bin/bash rbenv, passwd rbenv;

2, Need run "wget -qO- https://get.docker.com/ | sh" some times to connect the server.

3, Need to add current user into docker group;
usermod -aG docker <your-user-name>;

##Download Ubuntu image and create ssh image

#SSH to the new server