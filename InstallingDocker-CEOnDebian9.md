##Installing Docker-CE on Debian 9  

**Login as root**  

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  
______  
### Install and Configure Docker  

**1. Install additional utilities:**  

    apt-get install apt-transport-https ca-certificates curl gnupg2 wget software-properties-common gdebi  

**2. Install and configure firewall.**  

    apt-get -y install firewalld  
    firewall-cmd --zone=public --permanent --add-port=1000/tcp  
    firewall-cmd --zone=public --permanent --add-port=2375/tcp  
    firewall-cmd --zone=public --permanent --add-port=2376/tcp  
    firewall-cmd --reload  

**3. Create the docker group:**  

    groupadd docker  

**4. Add users to the docker group:**  

    usermod -aG docker <user>  

**5. Install docker-ce package:**  

- Goto the latest docker-ce package from [Docker Stable Downloads](https://download.docker.com/linux/debian/dists/stretch/pool/stable), place the mouse over the selected package, right click, and select copy link;  

- Download and install the latest docker (replace _copied-link-location_ with the link copied from the above step):  


      wget copied-link-location  
      gdebi docker-ce*.deb  


**6. Check proper installation:**  

    docker run --rm --name=hello hello-world

**7. Enable and start the docker service:**  

    systemctl enable docker.service  
    systemctl start docker.service  

**8. Reboot to install changes and automatically start the dockerd daemon.**  

    reboot  

Docker should be available to run without **root**/**sudo** by any user added to the docker group.  

If docker fails to start, check that **docker.service** is running  

    systemctl status docker.service  

If it is not running, repeat steps **7** and **8** at least once - sometimes, the first reboot of Debian does not always enable the service. 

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

