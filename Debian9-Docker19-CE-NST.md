<b><u>Installing Docker-CE on Debian 10.6.0 (+) and nsftables firewall</u></b>  

<p>
<b><u>Setup</u></b>
</p>

<ul>

<p>
 <u><b>Login as root</b></u>.
 <ul>  
 Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  
 </ul>  
</p>

<p>
 <u><b>Install additional utilities</b></u>.
 <ul>

    apt-get install apt-transport-https ca-certificates curl gnupg2 wget software-properties-common   

 </ul>
</p>

<p>
 <b><u>Create the docker group</u></b>
 <ul>

    groupadd docker  

 </ul>
</p>

<p>
 <u><b>Add users to the docker group</b></u>.
 <ul>

    usermod -aG docker <user>  

 </ul>
</p>

</ul>

<p>
 <b><u>Install docker-ce package</u></b>  

 <ul>
  <li>
  The latest stable version of <b>Docker-CE</b> is available from <a href="https://download.docker.com/linux/debian/dists/stretch/pool/stable">Docker Stable Downloads</a>. Select the processor type (e.g. - <b>amd64</b>), place the mouse over the selected package, right click and select the copy link function;  
  </li>  

  <li>
  Install the latest stable version with the link copied from the above step:  
  <li>  
   The <b>url</b> for the newest package at the time of this writing (August 24, 2019) is  
  </li>  

    docker-ce_19.03.2_3-0_debian-stretch_amd64.deb  

  </li>
 </ul>

 <ul>  
  Using the <b>url</b> above, the following commands will download and install the selected <b>docker-ce</b> package:  

    wget https://download.docker.com/linux/debian/dists/stretch/pool/stable/amd64/containerd.io_1.2.6-3_amd64.deb
    wget https://download.docker.com/linux/debian/dists/stretch/pool/stable/amd64/docker-ce-cli_19.03.2_3-0_debian-stretch_amd64.deb
    wget https://download.docker.com/linux/debian/dists/stretch/pool/stable/amd64/docker-ce_19.03.2_3-0_debian-stretch_amd64.deb
    gdebi dcontainerd.io_1.2.6-3_amd64.deb
    gdebi docker-ce-cli_19.03.2_3-0_debian-stretch_amd64.deb
    gdebi docker-ce_19.03.2_3-0_debian-stretch_amd64.deb

 </ul>
</p>
    
<p>
 <b><u>Check proper installation</u></b>
 <ul>

    docker run --rm --name=hello hello-world

 </ul>
</p>

<p>
 <b><u>Enable and start the docker service</u></b>
 <ul>

    systemctl enable docker.service  
    systemctl start docker.service  

 </ul>
</p>

<p>
 <b><u>Reboot</u></b>
 <ul>

    reboot  

  Docker should be available to run without <b>root</b> (or <i>sudo</i>) 
  by any user added to the docker group.  

  If docker fails to start, check that **docker.service** is running  

    systemctl status docker.service  

  If it is not running, try re-enable/re-start at least once
  <ul>

    systemctl enable docker.service  
    systemctl start docker.service  

  </ul>

  If that does not work, there is something wrong with the installation instructions<br />
  (or <i>it was not installed properly</i>).<br />

  Check the steps above and pay attention to the system responses.
 </ul>
</p>

<p>
 <b><u>Cleanup</u></b>
 <ul>

    rm *.deb  
    docker rmi hello-world  

</ul>
</p>

<hr />
<hr />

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



