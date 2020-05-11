Debian10 LXDE Installation
## Debian 9 + LXDE Desktop  

Refer to the resources listed at the end of this document for a list of additional resources and articles.  

<hr>  

In the following discussion, the computer is an <b>AMD-64</b> 4 x Quad-core CPU gaming system with 16 GB memory and 3 network adapters.  

The system will be configured as a network bridge and server.  The bridge will  allow authorized traffic to pass from the Internet adapter to either one, or both, of the local network adapters, providing network traffic isolation.  

<hr>  

<b><u><h2>Install Debian 9.11 DVD</h2></u></b>  

<b><u>Log-in as root</u></b>

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  

<b><u>Download and Install Debian 9.11 Minimal Spin.</u></b>  

Download the latest **Debian 9.11** DVD. Goto the Debian release repository at  

    http://www.debian.org/releases/stable/debian-installer/  

and select an appropriate image for the download.  The <i>amd64-DVD-1</i> iso image is recommended.  

<b>For example</b>:  

    http://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-9.11.0-amd64-DVD-1.iso


<i>ONLY</i> the first iso image in the 3-image DVD group is required if the Internet is available during installation.  

When the download completes, create a boot DVD and then boot it up.  

After the installation is started, when the <i>Choose Software to Install</i> screen appears, select the following items:  


    Standard system utilities  


Press continue to complete the installation;  

Eject the installation cd/dvd and reboot  

<b><u><h2>Install additional utilities</h2></u></b>  


Re-insert the original installation cd/dvd  

Update the apt cache  

    apt update  

Edit the file <b>/etc/apt/sources.list</b>. Comment out the cd repository, as follows:  

    #deb cdrom:  

Modify the following line in /etc/apt/sources.list  

    deb http://ftp.us.debian.org/debian/ stretch main   

and replace it with  

    deb http://ftp.us.debian.org/debian/ stretch main contrib non-free  

Update the apt cache  

    apt update
    apt upgrade  

Install utilities  

    apt install apt-transport-https apt apt-utils nano sudo net-tools firewalld curl wget network-manager resolvconf gdebi ssh openssh-server  

Eject the cd/dvd installation disk and reboot  

<b><u><h2>Create sudo users</h2></u></b>  

    usermod -aG sudo <username>  

<b><u><h2>Setup NetworkManager</h2></b></u>  

Edit the <b><i>/etc/NetworkManager/NetworkManager.conf</i></b> file and change the managed setting to <b>true</b>.  

    [ifupdown]
    managed=true

Restart the <b>NetworkManager</b>

    systemctl restart NetworkManager

<b><u><h2>Setup network adapters</h2></u></b>

Edit the file <b><i>/etc/network/interfaces</i></b>, modify the **enp0s3** interface definition, and configure additional interfaces, as follows:

    source /etc/network/interfaces.d/*  
    
    auto lo  
    iface lo inet loopback  
    
    auto enp0s3  
    iface enp0s3 inet static  
         address 192.168.0.254  
         network 192.168.0.0  
         netmask 255.255.255.0  
         gateway 192.168.0.1  
              dns-nameserver 8.8.8.8  
              dns-nameserver 8.8.4.4  
              dns-search internet.lan  
    
    auto enp0s8  
    iface enp0s8 inet static  
         address 192.168.1.254  
         network 192.168.1.0  
         netmask 255.255.255.0  
    
    auto enp0s9  
    iface enp0s9 inet static  
         address 192.168.2.254  
         network 192.168.2.0  
         netmask 255.255.255.0    


Setup <b>hostname</b> file to set a fully-qualified-name (fqn) for the host.  The Debian server will parse out the domain automatically  

    hostname debserver.internet.lan  

Restart the <b>NetworkManager</b>  

    systemctl restart NetworkManager  

<b><u><h2>Edit the local /etc/hosts file</h2></u></b>  

    127.0.0.1		localhost  
    
    192.168.0.254		debserver.internet.lan	debserver  
    192.168.1.254		debserver.intnet.lan  
    192.168.2.254		debserver.hostnet.lan  

<b><u>Update / Upgrade the Linux Kernel.</u></b>  

    apt update  
    apt upgrade  

<b><u><h2>Setup FirewallD.</h2></u></b>  

Enable <i>firewalld</i>  

    systemctl enable firewalld.service  
    systemctl start firewalld.service  

Open some ports.  

    firewall-cmd --zone=public --permanent --add-service=http  
    firewall-cmd --zone=public --permanent --add-service=https  
    firewall-cmd --zone=public --permanent --add-port=8000/tcp  
    firewall-cmd --reload  

Reboot and check the firewall status:  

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

    apt update  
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
      <br><u>Debian 9 Installation</u><br>  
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
