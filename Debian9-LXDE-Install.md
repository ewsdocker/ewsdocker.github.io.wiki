## Debian 9 + LXDE Desktop  

<b><u>Install Debian 9.4 DVD</u></b>  

Refer to the resources listed at the end of this document for a list of additional resources and articles.  

<hr>  

<b><u>Log-in as root</u></b>

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  

<b><u>Download and Install Debian 9.4 Minimal Spin.</u></b>  

Download the latest **Debian 9.4** DVD. Goto the Debian release repository at  

    http://www.debian.org/releases/stable/debian-installer/  

and select an appropriate image for the download.  The <i>amd64-DVD-1</i> iso image is recommended.  

<b>For example</b>:  

    http://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-9.4.0-amd64-DVD-1.iso

<i>ONLY</i> the first iso image in the 3-image DVD group is required.  

When the download completes, create a boot DVD and then boot it up.  

After the installation is started, when the <i>Choose Software to Install</i> screen appears, select the following items:  


    Standard system utilities  


Press continue to complete the installation;  

Eject the installation cd/dvd and reboot  

<b><u>Install additional utilities</u></b>  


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

<b><u>Create sudo users</u></b>  

    usermod -aG sudo <username>  

<b><u>Setup NetworkManager</b></u>  

Edit the <b><i>/etc/NetworkManager/NetworkManager.conf</i></b> file and change the managed setting to <b>true</b>.  

    [ifupdown]
    managed=true

Restart the <b>NetworkManager</b>

    systemctl restart NetworkManager

<b><u>Setup network adapters</u></b>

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

<b><u>Edit the local /etc/hosts file</u></b>  

    127.0.0.1		localhost  
    
    192.168.0.254		debserver.internet.lan	debserver  
    192.168.1.254		debserver.intnet.lan  
    192.168.2.254		debserver.hostnet.lan  

<b><u>Update / Upgrade the Linux Kernel.</u></b>  

    apt update  
    apt upgrade  

<b><u>Setup FirewallD.</u></b>  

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

<b><u>Install X-11 Server</u></b> (optional).

    apt update  
    apt install xorg chameleon-cursor-theme comixcursors-lefthanded comixcursors-lefthanded-opaque comixcursors-righthanded comixcursors-righthanded-opaque  
    reboot  

<b><u>Install LXDE desktop</u></b> (optional).

<b><U>NOTE</U></B>: X-11 Server <I>MUST</I> be installed first.

Install the <b>Lightweight X-11 Desktop Environment</b>, <b>LXDE</b> (installs <i>openbox</i> and <i>lightdm</i>)

    apt-get install lxde
    reboot

<b><u>Install VirtualBox Client</u></b> (VirtualBox Guests only).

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

<b><u>Install the <b>Google Chrome</b> browser</u></b>

cd to the download directory and run the following command:

    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

Install the downloaded file

    gdebi google-chrome*.deb

Cleanup.

    rm *.deb

Reboot.

<b><u>Switching to Console Mode</u></b>  

    systemctl set-default multi-user.target  
    reboot

<b><u>Switching to GUI Mode</u></b>  

    systemctl set-default graphical.target  
    reboot

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Debian9-Docker18-UserNs](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs)  
