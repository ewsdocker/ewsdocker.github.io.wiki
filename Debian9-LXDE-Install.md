## Debian 9 + LXDE Desktop  

<b><u>Install Debian 9.4 DVD</u></b>  

Refer to the resources listed at the end of this document for a list of additional resources and articles.  

<hr>  

In the following, login as root or use sudo before restricted commands.  

<b>Download and Install Debian 9.4 Minimal Spin.</b>  

- Download the latest Debian 9.4 DVD. Goto the Debian release repository at  

    Debian Installer  

and select an appropriate image for the download.  The amd64-DVD-1 iso image is recommended.  

For example:  

    http://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-9.4.0-amd64-DVD-1.iso

ONLY the first iso image in the 3-image DVD group is required.  

- When the download completes, create a boot DVD and then boot it up.  After the installation is started, when  the Choose Software to Install screen appears, select the following items:  

    Standard system utilities  

- Press continue to complete the installation;  

- Eject the installation cd/dvd and reboot  

<b>Install additional utilities</b>  

- Re-insert the original installation cd/dvd  

- Update the apt cache  

    apt update  

- Edit the file /etc/apt/sources.list and comment out the cd repository, as follows:  

    #deb cdrom:  

- modify the following line in /etc/apt/sources.list  

    deb http://ftp.us.debian.org/debian/ stretch main   

  and replace it with  

    deb http://ftp.us.debian.org/debian/ stretch main contrib non-free  

- Update the apt cache  

    apt update
    apt upgrade  

- Install utilities  

    apt install apt-transport-https apt apt-utils nano sudo net-tools firewalld curl wget network-manager resolvconf gdebi ssh openssh-server  

- Eject the cd/dvd installation disk and reboot  

**Create sudo users**  

    usermod -aG sudo <username>  

**Setup NetworkManager**  

- Edit the <b><i>/etc/NetworkManager/NetworkManager.conf</i></b> file and change the managed setting to <b>true</b>.  

    [ifupdown]
    managed=true

- Restart the NetworkManager

    systemctl restart NetworkManager

**Setup network adapters**

- Edit the file <b><i>/etc/network/interfaces</i></b>, modify the **enp0s3** interface definition, and configure additional interfaces, as follows:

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

- Setup hostname file to set a fully-qualified-name (fqn) for the host.  The Debian server will parse out the domain automatically  

    hostname debserver.internet.lan  

- Restart the NetworkManager  

    systemctl restart NetworkManager  

**Edit the local /etc/hosts file**  

    127.0.0.1		localhost
    
    192.168.0.254		debserver.internet.lan	debserver
    192.168.1.254		debserver.intnet.lan
    192.168.2.254		debserver.hostnet.lan

**Update / Upgrade the Linux Kernel.**
       
           apt update
           apt upgrade
           
     8. Setup FirewallD.
           
         a) Enable firewalld
       
              systemctl enable firewalld.service
              systemctl start firewalld.service
              
         b) Open some ports.
              
              firewall-cmd --zone=public --permanent --add-service=http
              firewall-cmd --zone=public --permanent --add-service=https
              firewall-cmd --zone=public --permanent --add-port=8000/tcp
              firewall-cmd --reload
           
         c) Reboot and check the firewall status:
           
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
       
     9. Reboot
       
     10. Install X-11 Server (optional)
       
           apt update
           
           apt install xorg chameleon-cursor-theme comixcursors-lefthanded comixcursors-lefthanded-opaque comixcursors-righthanded comixcursors-righthanded-opaque
           
           reboot
       
     11. Install LXDE desktop (optional)
       
       NOTE: X-11 Server should be installed first
       
         a) Install the Lightweight X-11 Desktop Environment, LXDE (installs openbox and lightdm)
              
                  apt-get install lxde
              
         b) reboot.
           
     12. Install VirtualBox Client (optional – VirtualBox Guests only):
       
         a) Install linux kernel support files for VirtualBox,
           
              apt-get install dkms
       
         b) Install the VirtualBox Guest Additions.
           
            ▪ Insert the VirtualBox Guest Additions DVD in the dvd drive
              
            ▪ Change to the mounted device
              
                  cd /media/cdrom0
              
              and run the Guest Additions installer
              
                  sh ./VBoxLinuxAdditions.run
              
            ▪  When it is completed, unmount / remove the VirtualBox Guest Additions DVD;
              
            ▪ To enable access to VirtualBox resources, on a per-user basis,
              
                  usermod -aG vboxsf <user name>
              
            ▪ Reboot.
       
     13. Install the Google Chrome browser (it’s self-contained flash plugin works, firefox/chromium does not)
              
         a) cd to the download directory and run the following command:
       
              wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
       
         b) install the downloaded file
           
              gdebi google-chrome*.deb
           
         c) Cleanup.
           
              rm *.deb
           
         d) Reboot.
       
     14. Install docker-ce
       
           Follow the steps in the document 
           
              Debian 9.0.0 – Docker
       
     15. Returning to Console Mode
       
           To return to console mode,
           
              systemctl set-default multi-user.target
           
           and returning to GUI mode
           
              systemctl set-default graphical.target
       
     16. 
Resources

       How to install a Debian 9 (Stretch) Minimal Server at Howto Forge
       Installation of Debian 9 (Stretch) Minimal Server at TechMint – Linux Howto’s Guide
       How to install Debian 9 Stretch – Step by Step Tutorial with Screen Shots at Itz Geek
       
       Debian minimal install guide step-by-step by Arnad Satapathi on the FixMyNix website.
       How to install Xfce on the Debian Wiki Xfce website.
       
       Installing subuser at subuser.org
       
       How to Install docker on Ubuntu 16.04 at ItzGeek
       
       FirewallD – Open a Port or Service on the FirewallD website.
       firewall-cmd man page (also at firewall-cmd)
       
       Welcome to the LXDE Wiki at LXDE Wiki
       
       NetworkConfiguration at Debian Wiki
       NetworkManager at Debian Wiki

       Amp Up Your Multimedia Experience On Debian 9 Stretch Linux at LinuxConfig
       
       Caching Nameserver using dnsmasq by George Notaras on the G-Loaded Journal website.
       
       Google Chrome Web Browser installation on Debian 9 Stretch Linux at LinuxConfig.org
       
     17. x
     18. x
     19. x
     20. x
     
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Debian9-Docker18-UserNs](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs)  
