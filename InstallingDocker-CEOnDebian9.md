##Installing Docker-CE on Debian 9  

**Login as root**  

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  
______  
### Install and Configure Docker  

**1. Install additional utilities:**  

    apt-get install apt-transport-https ca-certificates curl gnupg2 wget software-properties-common gdebi  

**2. Create the docker group:**  

    groupadd docker  

**3. Add users to the docker group:**  

    usermod -aG docker <user>  

**4. Install docker-ce package:**  

- Goto the latest docker-ce package from [Docker Stable Downloads for Docker](https://download.docker.com/linux/debian/dists/stretch/pool/stable), place the mouse over the selected package, right click, and select copy link  

- Download and install the latest docker (replace _copied-link-location_ with the link copied from the above step):  


      wget copied-link-location  
      gdebi docker-ce*.deb  


**5. Check proper installation:**  

    docker run --rm --name=hello hello-world

**6. Install and configure firewall.**  

    apt -y install firewalld  
    firewall-cmd --zone=public --permanent --add-port=1000/tcp  
    firewall-cmd --zone=public --permanent --add-port=2375/tcp  
    firewall-cmd --zone=public --permanent --add-port=2376/tcp  
    firewall-cmd --reload  

**7. Enable and start the docker service:**  

    systemctl enable docker.service  
    systemctl start docker.service  

**8. Reboot to install changes and automatically start the dockerd daemon.**  

    reboot  

Docker should be available to run without sudo by any user added to the docker group.  

If docker fails to start, check that **docker.service** is running  

    systemctl status docker.service  

If it is not running, repeat steps **7** and **8** at least once - sometimes, the first reboot of Debian does not always enable the service. 

______
### Enable user namespace remapping (a.k.a. Subordinate uid/gid mapping)

**After following this procedure, previously downloaded images and/or created containers will NO LONGER be available with _docker images_ or _docker ps -a_.**  They may be restored by changing the name of **/etc/docker/daemon.json** and then rebooting, at the cost of subordinate namespaces no longer being available.

For a detailed discussion of how **Subordinate uid/gid mapping** works, refer to the _Resources_ list at the end of this document.  In particular,  [**Use Linux user namespaces to fix permissions in docker volumes**](https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/), at [_Jujens Blog_](https://www.jujens.eu/), is an excellent reference.
______

#### Note:  

The procedure below is not what the _user-namespace_ reference requires, but it is close.  In particular, _userns-remap_ is supposed to be any user in the _passwd_ file, but does not have to be login capable.  However, that would not work on either **Debian 9.2** or **Debian 9.3** with the following docker versions: **17.09.x**, **17.10.x** and **17.12.x**.  

The following procedure appears to work, and is use on **Debian 9.2 using docker-ce 17.09**, and on **Debian 9.3 using docker-ce versions 17.10 and 17.12**:

**1. Edit the file /etc/docker/daemon.json**

Add the following:  

    {  
    “userns-remap”: “<user>”  
    }  

where _<user>_ is the user being added to _subuid_ and _subgid_.

Note: Use comma (,) to separate entries in daemon.json.

**2. Configure subordinate user identifiers**  

Edit the file **/etc/subuid** and add user id's to be mapped, as shown below.  

The format of the **/etc/subuid** file is  

    user-name:user-id:count  

For example,  

    jay:1000:1  
    jay:100000:65536  

**3. Configure subordinate group identifiers**  

Edit the file **/etc/subgid** and add user group id's to be mapped, as shown below.  

The format of the **/etc/subgid** file is  

    user-name:group-id:count  

For example,  

    jay:1002:65536  
    jay:100000:65536  

where _1002_ is the _group-id of the **docker** group_, instead of the **user-group** id.  

**4. Reboot to install the changes.**  

______
### Test user-remapping

**Login as a user for the following tests**

**1. Download and start a simple command-shell container**

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

**2. At the # prompt, create a file** 

    touch /testdir/testfile  

**3. Check ownership of the file**  

    ls -l /testdir/testfile  
    ls -ln /testdir/testfile  

The first output should show ownership by **root:root**, and the second output should show ownership by **1:1**.  

**4. Exit the docker container (exit)**  

Check the file ownership of the newly created **/tmp/testfile**  

    ls -l /tmp/testfile  
    ls -ln /tmp/testfile  

the first output should show ownership by **user-name:docker-group**, and the second output should show ownership by **user-id:docker-group-id**.  

For the examples above, the output should show owned by **jay:docker** and **1000:1002**.  

______
### Docker-Compose

**1. Install docker-compose**  

Goto the docker-compose releases page (https://github.com/docker/compose/releases/) and select the newest release.  Download and install docker-compose  

    curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose  
    chmod +x /usr/local/bin/docker-compose  

**2. Test installation:**  

    docker-compose --version  

______
## Resources  

- [**Get Docker CE for Debian**](https://docs.docker.com/engine/installation/linux/docker-ce/debian/#set-up-the-repository) at [_Docker Docs_](https://docs.docker.com)  
- [**How-to Install Docker Engine on Diabian 9 Strecth Linux**](https://linuxconfig.org/how-to-install-docker-engine-on-debian-9-stretch-linux) at [_Linux Config_](https://linuxconfig.org)  
- [**Docker Community Edition for Debian**](https://docs.docker.com/engine/installation/linux/docker-ce/debian/) at[_Docker Docs_](https://docs.docker.com)  
- [**Post Installation Steps for Linux**](https://docs.docker.com/engine/installation/linux/linux-postinstall/) at [_Docker Docs_](https://docs.docker.com)  
- [**Blowb – 3.2. Install Docker**](http://docs.blowb.org/setup-host/docker.html) at [_Blowb Docs_](http://docs.blowb.org)  
----
- [**How to install docker-compose on Debian 9 (Stretch)**](https://www.howtoinstall.co/en/debian/stretch/docker-compose) at [_How To Install_](https://www.howtoinstall.co)  
- [**Install Docker Compose**](https://docs.docker.com/compose/install/) at [_Docker Docs_](https://docs.docker.com)  
----
- [**Isolate containers with an user namespace**](https://docs.docker.com/engine/security/userns-remap/) at [_Docker Docs_](https://docs.docker.com)  
- [**Hardening Docker Hosts With User Namespaces**](https://www.linux.com/blog/learn/2017/8/hardening-docker-hosts-user-namespaces) at [_Linux.com_](https://www.linux.com/)  
- [**User Namespaces**](http://man7.org/linux/man-pages/man7/user_namespaces.7.html) at [_Linux Programmers_](http://man7.org)  
- [**Use Linux user namespaces to fix permissions in docker volumes**](https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/) at [_Jujens Blog_](https://www.jujens.eu)  
- [**Namespaces in operation, part 1: namespaces overview**](https://lwn.net/Articles/528078/) at [_LWN.net_](https://lwn.net/)  
- [**User namespaces progress**](https://lwn.net/Articles/528078/) at [_LWN.net_](https://lwn.net/)  
- [**Using User Namespaces on Docker**](https://coderwall.com/p/s_ydlq/using-user-namespaces-on-docker) at [_Coderwall_](https://coderwall.com/)  
- [**Container Namespaces - Deep Dive into Container Networking**](https://platform9.com/blog/container-namespaces-deep-dive-container-networking/) at [_Platform 9_](https://platform9.com/)  

----
- [**Blowb – 3.3. Set up Dnsmasq**](http://docs.blowb.org/setup-host/dnsmasq.html) at [_Blowb Docs_](http://docs.blowb.org)  
- [**Overriding Docker DNS Servers**](https://blog.rendle.io/a-quick-note-on-docker-dns-resolution/) at [_The Codeface_](https://blog.rendle.io)  

