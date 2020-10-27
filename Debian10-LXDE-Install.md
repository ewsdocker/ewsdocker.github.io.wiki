## Debian 10 + LXDE Desktop  

Refer to the resources listed at the end of this document for a list of additional resources and articles.  

<hr>  

In the following discussion, the computer is an <b>AMD-64</b> 4 x Quad-core CPU gaming system with 16 GB memory and 3 network adapters.  

The system will be configured as a network bridge and server.  The bridge will  allow authorized traffic to pass from the Internet adapter to either one, or both, of the local network adapters, providing network traffic isolation.  

<hr>  

<p>
<b><u><h2>Install Debian 10.0.6 DVD</h2></u></b> - October 25, 2020. 
</p>

<p>
<b><u>Log-in as root</u></b>
</p>

<p>
Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  
</p>

<b><u>Download and Install Debian 10.0.6 Minimal Spin.</u></b>  

Download the latest <b>Debian 10.0.6</b> DVD. Goto the Debian release repository at  

    http://www.debian.org/releases/stable/debian-installer/  

and select an appropriate image for the download.  The <i>amd64-DVD-1</i> iso image is recommended.  

<b>For example</b>:  

    https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-10.6.0-amd64-DVD-1.iso


<i>ONLY</i> the first iso image in the 3-image DVD group is required if the Internet is available during installation.  

When the download completes, create a boot DVD and then boot it up.  

After the installation is started, when the <i>Choose Software to Install</i> screen appears, select the following items:  


    Standard system utilities  


Press continue to complete the installation;  

Eject the installation cd/dvd and reboot  

<b><u><h2>Install additional utilities</h2></u></b>  

Edit the file <b>/etc/apt/sources.list</b>. Comment out the cd repository, as follows:  

    #deb cdrom:  

Modify the following line in /etc/apt/sources.list  

    deb http://ftp.us.debian.org/debian/ buster main   

and replace it with  

    deb http://ftp.us.debian.org/debian/ buster main contrib non-free  

Update the apt cache  

    apt update
    apt upgrade  

Install utilities  

    apt install apt-transport-https apt apt-utils nano sudo net-tools firewalld curl wget network-manager resolvconf gdebi ssh openssh-server  

<b><u><h2>Create sudo users</h2></u></b>  

    usermod -aG sudo <username>  

<b>Reboot</b> to install the new software.  

<b><u><h2>Setup NetworkManager</h2></b></u>  

Edit the <b><i>/etc/NetworkManager/NetworkManager.conf</i></b> file and change the managed setting to <b>true</b>.  

    [ifupdown]
    managed=true

<b><u><h2>Setup network adapters</h2></u></b>

Edit the file <b><i>/etc/network/interfaces</i></b>, modify the <b>enp0s3</b> interface definition, and configure additional interfaces, as follows:

    source /etc/network/interfaces.d/*  
    
    auto lo  
    iface lo inet loopback  
    
    auto enp0s3  
    iface enp0s3 inet static  
         address 192.168.0.148  
         network 192.168.0.0  
         netmask 255.255.255.0  
         gateway 192.168.0.1  
              dns-nameserver 8.8.8.8  
              dns-nameserver 8.8.4.4  
              dns-search internet.lan  
    
    auto enp0s8  
    iface enp0s8 inet static  
         address 192.168.1.148  
         network 192.168.1.0  
         netmask 255.255.255.0  
    
    auto enp0s9  
    iface enp0s9 inet static  
         address 192.168.2.148  
         network 192.168.2.0  
         netmask 255.255.255.0    

<b><u><h2>Edit the local /etc/hosts file</h2></u></b>  

    127.0.0.1	         localhost.internet.lan
    127.0.1.1                ldc-dev-deb.internet.lan  
    
    192.168.0.148		ldc-dev-deb.internet.lan	ldc-dev-deb  
    192.168.1.148		ldc-dev-deb.intnet.lan  
    192.168.2.148		ldc-dev-deb.hostnet.lan  

Setup <b>hostname</b> file to set a fully-qualified-name (fqn) for the host.  The Debian server will parse out the domain automatically  

    hostname ldc-dev-deb.internet.lan  

<b>Reboot</b> to install the changes.  

<b><u><h2>Setup FirewallD.</h2></u></b>  

 <dl>
 <dt><b>Note:</b></dt> 
  <dd>
   <p>
   The current release of <i>iptables 1.8.2-4</i>, in the <i>buster main</i> 
   repository has a logic flaw (a.k.a. bug) that can keep <i>firewalld</i> 
   from running properly. 
   This bug has been fixed beginning with <i>iptables 1.8.3</i>.
   </p>

   <p>
   The following steps are recommended as a work-around until the <i>buster main</i> 
   repository version of <i>iptables</i> is <i>1.8.3</i> or newer.
   </p>
   
   <ol>
   <li>Add the following line to the end of the <i>apt/sources.list</i> file:

    echo "deb http://deb.debian.org/debian buster-backports main contrib non-free" >> /etc/apt/sources.list  

   </li>
   <li>Reload the apt repositories:

    apt-get -y update  

   </li>
   <li>Install the newer version of <i>iptables</i> (version 1.8.5 on 2020-10-26)
   
    apt-get -t buster-backports install -y iptables

   </li>
   </ol>
  </dd>
</dl>

<b>Enable <i>firewalld</i></b>  

    systemctl enable firewalld.service  
    systemctl start firewalld.service  

Open some ports.  

    firewall-cmd --zone=public --permanent --add-service=http  
    firewall-cmd --zone=public --permanent --add-service=https  
    firewall-cmd --zone=public --permanent --add-port=8000/tcp  
    firewall-cmd --reload  

<b>Reboot</b> and check the firewall status:  

    #sudo firewall-cmd --zone=public --list-all  
    
    public (default, active)  
    interfaces: enp0s3 enp0s8 enp0s9  
    sources:  
    services: http https ssh  
    ports: 8000/tcp  
    masquerade: no  
    forward-ports:  
    icmp-blocks:  
    rich rules:  

<b><u><h2>Install X-11 Server</h2></u></b> (optional).

    apt install xorg chameleon-cursor-theme comixcursors-lefthanded comixcursors-lefthanded-opaque comixcursors-righthanded comixcursors-righthanded-opaque  
    reboot  

<b><u><h2>Install LXDE desktop</h2></u></b> (optional).

<b><u><h2>NOTE</h2></u></b>X-11 Server <i>MUST</i> be installed first.

<ol>
  <li>Install the <b>Lightweight X-11 Desktop Environment</b>, <b>LXDE</b> (installs <i>openbox</i> and <i>lightdm</i>)  

      apt-get install lxde  
      reboot  

  </li>  
  <li>  
    At the <b>LightDM</b> login manager, change the Desktop type from <i><b>Default xsession</b></i> to <i><b>LXDE</b></i>  
  </li>  
</ol>  

<b><u><h2>Install VirtualBox Client</h2></u></b> (VirtualBox Guests only).

Install <i>linux kernel</i> support files for <b>VirtualBox</b>,  

    apt-get install dkms  

Insert the <b>VirtualBox Guest Additions DVD</b> in the dvd drive  

Change to the mounted device  

    cd /media/cdrom0

and run the <i>Guest Additions Installer</i>

    sh ./VBoxLinuxAdditions.run

When it is completed, unmount / remove the <b>VirtualBox Guest Additions DVD</b>;

To enable access to <b>VirtualBox</b> resources, on a per-user basis,

    usermod -aG vboxsf <user name>

Reboot.

<b><u><h2>Install the <b>Google Chrome</b> browser</h2></u></b>

cd to the download directory and run the following command:

    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

Install the downloaded file

    gdebi google-chrome*.deb

Cleanup.

    rm *.deb

Reboot.

<b><u><h2>Switching to Console Mode</h2></u></b>  

    systemctl set-default multi-user.target  
    reboot

<b><u><h2>Switching to GUI Mode</h2></u></b>  

    systemctl set-default graphical.target  
    reboot

<table>  
  <caption><h2><u>Resources</u></h2></caption>  
  <tr>  
    <th colspan=3>  
      <br><u>Debian 10 Installation</u><br>  
    </th>  
  </tr>  

  <tr>  
    <td><a href="https://www.howtoforge.com/tutorial/debian-minimal-server/"><b>How to install a Debian 9 (Stretch) Minimal Server</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://www.howtoforge.com">Howto Forge</a></td>  
  </tr>  

  <tr>  
    <td><a href="https://www.tecmint.com/installation-of-debian-9-minimal-server/"><b>Installation of Debian 9 (Stretch) Minimal Server</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://www.tecmint.com">TechMint</a></td>  
  </tr>  

  <tr>  
    <td><a href="http://www.itzgeek.com/how-tos/linux/debian/how-to-install-debian-9-stretch-step-by-step-tutorial-with-screenshots.html"><b>How to install Debian 9 Stretch – Step by Step Tutorial with Screen Shots</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="http://www.itzgeek.com">Itz Geek</a></td>  
  </tr>  

  <tr>  
    <td><a href="https://fixmynix.com/step-by-step-debian-minimal-install-guide/"><b>Debian minimal install guide step-by-step by Arnad Satapathi</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://fixmynix.com">FixMyNix</a></td>  
  </tr>  

  <tr>  
    <th colspan="3"><br><u>Debian 9 Desktop Installation</u></td>  
  </tr>  

  <tr>  
    <td><a href="https://wiki.lxde.org/en/Main_Page"><b>Welcome to the LXDE Wiki</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://wiki.lxde.org">LXDE Wiki</a></td>  
  </tr>  

  <tr>  
    <td><a href="https://wiki.debian.org/Xfce"><b>How to install Xfce</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://wiki.debian.org/">Debian Wiki</a></td>  
  </tr>  

  <tr>  
    <td colspan="3"><br><center><b><u>Debian 9 Network Setup</u></b></center></td>  
  </tr>  

  <tr>  
    <td><a href="https://wiki.debian.org/NetworkConfiguration"><b>NetworkConfiguration</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://wiki.debian.org">Debian Wiki</a></td>  
  </tr>  

  <tr>  
    <td><a href="https://wiki.debian.org/NetworkManager"><b>NetworkManager</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://wiki.debian.org">Debian Wiki</a></td>  
  </tr>  

  <tr>  
    <td><a href="http://www.firewalld.org/documentation/howto/open-a-port-or-service.html"><b>FirewallD – Open a Port or Service</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="http://www.firewalld.org">FirewallD</a></td>  
  </tr>  

  <tr>  
    <th colspan="3"><br><u>Debian 9 Internet</u></td>  
  </tr>  

  <tr>  
    <td><a href="https://linuxconfig.org/google-chrome-web-browser-installation-on-debian-9-stretch-linux"><b>Google Chrome Web Browser Installation</b></a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://linuxconfig.org">LinuxConfig.ORG</a></td>  
  </tr>  

</table>  
       
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Debian9-Docker18-UserNs](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs)  
