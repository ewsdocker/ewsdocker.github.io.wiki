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

### Docker-Compose

**1. Install docker-compose**  

Goto the docker-compose releases page (https://github.com/docker/compose/releases/) and select the newest release.  Download and install docker-compose  

    curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose  
    chmod +x /usr/local/bin/docker-compose  


**2. Test installation:**  

    docker-compose --version  

______  

### Resources  

<table border=0>
<!--
  <tr>
    <th>Document Title</th>
    <th>&nbsp;</th>
    <th>Web Site</th>
  </tr>
-->
  <tr>
    <th colspan=3>
      <br>
      Installing Docker-CE for Debian
      <br>
    </th>
  </tr>

  <tr>
    <td>
      <a href="https://docs.docker.com/engine/installation/linux/docker-ce/debian/#set-up-the-repository">Get Docker CE for Debian</a>
    </td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td>
      <a href="https://docs.docker.com">Docker Docs</a>  
    </td>
  </tr>

  <tr>
    <td><a href="https://linuxconfig.org/how-to-install-docker-engine-on-debian-9-stretch-linux">How-to Install Docker Engine on Diabian 9 Strecth Linux</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://linuxconfig.org">Linux Config</a></td>  
  </tr>

  <tr>
    <td><a href="https://docs.docker.com/engine/installation/linux/docker-ce/debian/">Docker Community Edition for Debian</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://docs.docker.com">Docker Docs</a></td>
  </tr>

  <tr> 
    <td><a href="https://docs.docker.com/engine/installation/linux/linux-postinstall/">Post Installation Steps for Linux</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://docs.docker.com">Docker Docs</a></td>
  </tr>

  <tr>
    <td><a href="http://docs.blowb.org/setup-host/docker.html">Blowb – 3.2. Install Docker</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="http://docs.blowb.org">Blowb Docs</a></td>  
  </tr>

  <tr>
    <td><a href="https://www.howtoinstall.co/en/debian/stretch/docker-compose">How to install docker-compose on Debian 9 (Stretch)</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://www.howtoinstall.com">How To Install</a></td>  
  </tr>

  <tr>
    <th colspan=3>
      <br>
      Installing Docker Compose for Debian
      <br>
    </th>
  </tr>

  <tr>
    <td><a href="https://docs.docker.com/compose/install/">Install Docker Compose</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://docs.docker.com">Docker Docs</a></td>  
  </tr>

  <tr>
    <th colspan=3>
      <br>
      DNS Masq and Overriding Docker DNS Servers
      <br>
    </th>
  </tr>

  <tr>
    <td><a href="http://docs.blowb.org/setup-host/dnsmasq.html">Blowb – 3.3. Set up Dnsmasq</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="http://docs.blowb.org">Blowb Docs</a></td>
  </tr>

  <tr>
    <td><a href="https://blog.rendle.io/a-quick-note-on-docker-dns-resolution/">Overriding Docker DNS Servers</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://blog.rendle.io">The Codeface</a></td>  
  </tr>

</table>

<br><hr><br>


