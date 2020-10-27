## Installing Docker-CE on Debian 10  

Perform the following steps:

**1. Login as root**  

<ul>  
Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  
</ul>  

**2. Install additional utilities:**  

    apt-get install apt-transport-https ca-certificates curl gnupg2 wget software-properties-common git gdebi firewalld  

**3. Start and configure firewall.**

  **Check firewall status**  
  
    systemctl status firewalld
    
  If the firewall is not running, enable and start  _firewalld_
       
    systemctl enable firewalld.service
    systemctl start firewalld.service  

   **Open docker-ce ports**.  
    
    firewall-cmd --zone=public --permanent --add-port=1000/tcp  
    firewall-cmd --zone=public --permanent --add-port=2375/tcp  
    firewall-cmd --zone=public --permanent --add-port=2376/tcp  
    firewall-cmd --reload  

**4. Create the docker group** (this step might not be necessary on newer releases of Docker-CE):  

    groupadd --gid=1001 docker  

**5. Add users to the docker group:**  

    usermod -aG docker <user>  

**6. Install docker-ce package:**  

<ul>
  <li>
    The latest stable version of <b>Docker-CE</b> is available from <a href="https://download.docker.com/linux/debian/dists/stretch/pool/stable">Docker Stable Downloads</a>. Select the processor type (e.g. - <b>amd64</b>), place the mouse over the selected package, right click and select the copy link function;  
  </li>  

  <li>
    Install the latest stable version with the link copied from the above step:  
    <li>  
      The <b>url</b> for the newest package at the time of this writing (October 25, 2020) is  
    </li>  

    docker-ce_19.03.13~3-0~debian-buster_amd64.deb  

  </li>
</ul>

<ul>  
Using the <b>url</b> above, the following commands will download and install the selected <b>docker-ce</b> package:  
</ul>  

    wget https://download.docker.com/linux/debian/dists/buster/pool/stable/amd64/containerd.io_1.3.7-1_amd64.deb
    wget https://download.docker.com/linux/debian/dists/buster/pool/stable/amd64/docker-ce-cli_19.03.13~3-0~debian-buster_amd64.deb
    wget https://download.docker.com/linux/debian/dists/buster/pool/stable/amd64/docker-ce-cli_19.03.13~3-0~debian-buster_amd64.deb
    gdebi containerd.io_1.3.7-1_amd64.deb
    gdebi docker-ce-cli_19.03.13~3-0~debian-buster_amd64.deb
    gdebi docker-ce_19.03.13~3-0~debian-buster_amd64.deb

    
**7. Check proper installation:**  

    docker run --rm --name=hello hello-world

**8. Enable and start the docker service:**  

    systemctl enable docker.service  
    systemctl start docker.service  

**9. Reboot to install changes and automatically start the dockerd daemon.**  

    reboot  

Docker should be available to run without **root**/**sudo** by any user added to the docker group.  

If docker fails to start, check that **docker.service** is running  

    systemctl status docker.service  

If it is not running, repeat steps **8** and **9** at least once - sometimes, the first reboot of Debian does not always enable the service.  

**10. Cleanup**  


    rm -f *.deb  
    docker rmi hello-world  

______  

### Docker-Compose

**1. Install docker-compose**  

Goto the docker-compose releases page (https://github.com/docker/compose/releases/) and select the newest release.  Download and install docker-compose  

    curl -L https://github.com/docker/compose/releases/download/1.24.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose  
    chmod +x /usr/local/bin/docker-compose  


**2. Test installation:**  

    docker-compose --version  

<br>
<hr>
<br>

<table>
  <caption><h3>Resources</h3></caption>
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
    <td><a href="https://www.howtoinstall.co/en/debian/stretch/docker-compose">How to install docker-compose on Debian 9 (Stretch)</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://www.howtoinstall.com">How To Install</a></td>  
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

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Debian9-Docker18-UserNs](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs)  

