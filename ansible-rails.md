## Installation

* `sudo easy_install pip`
* `sudo pip install ansible`
* `ansible --version           # check installation`
* `sudo apt-get install software-properties-common`
* `sudo apt-add-repository ppa:ansible/ansible`
* `sudo apt-get update`
* `sudo apt-get install ansible`

## Inventory defines hosts(servers)

default inventory file: /etc/ansible/hosts

~~~~~ hosts
[web]
192.168.22.10
192.168.22.11
[local]
127.0.0.1
~~~~~

* `echo "127.0.0.1" > ~/ansible_hosts`
* `export ANSIBLE_HOSTS=~/ansible_hosts`

## Running commands
Once we have an inventory configured, we can start running Tasks against the defined servers.
Ansible will assume you have SSH access available to your servers, usually based on SSH-Key.

`ansible all -i ~/ansible_hosts -m ping -k -u Robin           # check config`
`ansible local -i ~/ansible_hosts -m ping                     # using ssh config`

Let's cover these commands:
* all - Use all defined servers from the inventory file
* -m ping - Use the "ping" module, which simply runs the ping command and returns the results
* -s - Use "sudo" to run the commands
* -k - Ask for a password rather than use key-based authentication
* -u vagrant - Log into servers using user vagrant



## Modules

Ansible uses "modules" to accomplish most of its Tasks. Modules can do things like install software, copy files, use templates and much more

`ansible all -s -m shell -a 'apt-get install nginx'`

`ansible all -s -m apt -a 'pkg=nginx state=installed update_cache=true'`

This will use the apt module to update the repository cache and install Nginx (if not installed).

Going over the command:
all - Run on all defined hosts from the inventory file
-s - Run using sudo
-m apt - Use the apt module
-a 'pkg=nginx state=installed update_cache=true' - Provide the arguments for the apt module, including the package name, our desired end state and whether to update the package repository cache or not

## Playbook
### Task
Playbooks can run multiple Tasks and provide some more advanced functionality that we would miss out on using ad-hoc commands. Playbooks and Roles in Ansible all use Yaml.
~~~~~ nginx.yml
---
- hosts: local
  tasks:
    - name: Install Nginx
      apt: pkg=nginx state=installed update_cache=true
      notify:
        - Start Nginx

  handlers:
    - name: Start Nginx
      service: name=nginx state=started
~~~~~

* `ansible-playbook -s nginx.yml`
 -s means using sudo
* `ansible-playbook -i hosts.ini bootstrap.yml --user root`

### Handler

A Handler will take an action when called by an event it listens for.
This particular Handler uses the Service module, which can start, stop, restart, reload (and so on) system services. Here we simply tell Ansible that we want Nginx to be started.

## Code Repository

<https://github.com/robinshi007/ansible-rails>
