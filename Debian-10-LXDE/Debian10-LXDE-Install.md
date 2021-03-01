<h2><b><u>Debian 10 + LXDE Desktop</u></b></h2>  

<ul>
 December 3, 2020 - Revised to <i>Debian 10.6-0</i>.
</ul>

<hr />

<b><u>Contents</u></b>
<ul>
 <dl>
 <dt><a href="#Overview">Hardware Overview</a></dt>
  <dd>
   A description of the involved hardware.
  </dd>

  <dt><a href="#InstallDeb">Install Debian 10 DVD</a></dt>
  <dd>
   Step-by-step installation instructions to create a <i><b>Debian 10</b></i>-based
   workstation.
   <ul>
   <br />
    <li><a href="#download">Download Debian 10 ISO</a></li>
    <li><a href="#installation">Installation</a></li></li>
    <li><a href="#setup-util">APT Setup and Additional Utilities</a></li>
    <li><a href="#utils">Install utilities</a></li>
    <li><a href="#sudo">Create sudo users</a></li>
    <li><a href="#GPM">About GPM Mouse</a></li>
    
   </ul>
  </dd>

  <dt><a href="#net-resolv">Networking and Resolver</a></dt>
  <dd>
   Configure <i>Network Manager</i>, <i></i>.
   <ul>
   <br />

   <li><a href="#netman">Setup Network Manager</a></li>
   <li><a href="#netadpt">Setup network adapters</a></li>
   <li><a href="#hostdns">Update the <i>hosts</i> file</a></li>
   <li><a href="#sethost">Setup hostname</a></li>
   <li><a href="#setresolv">Setup IP Resolver</a></li>
   <ul>
   <li><a href="#resolvpkg">Install the <i>resolvconf</i> package</a></li>
   <li><a href="#resolvenb">Enable and start <i>resolvconf</i></a></li>
   <li><a href="#resolvdb">Setup the <i>resolvconf</i> database</a></li>
   <ul>
   <li><a href="#resolvdbhd">Create a <i>head</i> file</a></li>
   <li><a href="#resolvdbbs">Create a <i>base</i> file</a></li>
   <li><a href="#resolvdbtl">Create a <i>tail</i> file</a></li>
   <li><a href="#resolvren">Enable Resolver to auto start on boot start-up</a></li>
   <li><a href="#resolvcom">Update the <i>resolv.conf</i> file from the database settings</a></li>
   </ul>

   </ul>

   </ul>
  </dd>

  <dt><a href="#storage">Add Storage Drives</a></dt>
  <dd>
   (Optional). Create/Install Storage Drives.
   <ul>
   <br />

   <li><a href="#storadd">Install additional storage drives</a></li>

   </ul>
  </dd>

  <dt><a href="#firewall">Firewalls</a></dt>
  <dd>
   Select <i>nftables</i> or <i>iptables</i> firewall.
   <ul>
   <br />

   <li><a href="#nftables">Install the <i>nftables</i> firewall</a></li>
   <ul>
   <li><a href="#nftstrat">nftables strategies</a></li>
   </ul>
   <li><a href="#fwalld">Setup FirewallD</a></li>

   </ul>
  </dd>

  <dt><a href="#docker-ce">Docker-CE</a></dt>
  <dd>
   Install and setup <i>docker</i>.
   <ul>
   <br />

   <li><a href="#dckrce">Install Docker-CE 19</a></li>

   </ul>
  </dd>

  <dt><a href="#GUI">GUI Desktop</a></dt>
  <dd>
   Install and setup a gui desktop environment.
   <ul>
   <br />

   <li><a href="#guimouse">Disable GPM Mouse</a></li>
   <li><a href="#guix11">Install X-11 Server</a></li>
   <li><a href="#guilxde">Install LXDE desktop</a></li>

   </ul>
  </dd>

  <dt><a href="#guiend">Complete the Installation of GUI Desktop</a></dt>
  <dd>
   Complete the setup.
   <ul>
   <br />

   <li><a href="#vbox">Install <b>VirtualBox</b> client</a></li>
   <li><a href="#googlechrome">Install the <b>Google Chrome</b> browser</a></li>

   </ul>
  </dd>

  <dt><a href="#conmod">Console Display Mode</a></dt>
  <dd>
   Console display mode.
   <ul>
   <br />

   <li><a href="#conmulti">Switch to Console Mode</a></li>
   <li><a href="#congui">Switch to Graphical Mode</a></li>

   </ul>
  </dd>

  <dt><a href="#resources">Resources</a></dt>
  <dd>
   Internet-based Reading Resources
   <ul>
   <br />

   <li><a href="#deb10">Debian 10 Installation</a></li>
   <li><a href="#deb10net">Debian 10 Network Installation and Setup</a></li>
   <li><a href="#deb10nft">Debian 10 nftables</a></li>
   <li><a href="#deb10sec">Debian 10 Security</a></li>
   <br />
   <li><a href="#deb9inst">Debian 9 Desktop Installation</a></li>
   <li><a href="#deb9net">Debian 9 Network Setup</a></li>
   <li><a href="#deb9intnet">Debian 9 Internet</a></li>
   </ul>
  </dd>

</ul>

<hr />

<p>
 Refer to the <a href="#resources">resources</a> listed at the end 
 of this document for a list of additional resources and articles.  
</p>

<hr />

<a href="#Overview"></a><b><u>Hardware Overview</u></b>

<ul>
<p>  
 In the following discussion, the computer is an <b>AMD-64</b> Quad-core CPU 
 desktop system with 16 GB memory, 2 physical (Ethernet) network adapters, and
 at least one virtual (Ethernet) network adapter.  
</p>

<p>
 The system will be configured as a desktop workstation platform with 2 network adapters:
 
 
 <dl>
 
 <dt><u>enp0s3</u> - Internet Lan Adapter</dt>
  <dd>
   <br />
   An Ethernet adapter, providing the global Internet (or External netwrok) interface. 
   All Internet traffic passes through here.
   <br />
   <br />
   Host name: <b>deb-10-6-ws</b><br \>
   Host fqn: <b>deb-10-6-ws.internet.lan</b><br />
   Host address: <b>192.168.0.254</b><br \>
   <ul>
   Network name: <b>internet.lan</b><br \>
   Network address: <b>192.168.0.0</b><br \>
   Network mask: <b>255.255.252.0</b><br \>
   Network gateway: <b>192.168.0.1</b><br \>
   </ul>
  </dd>

 <dt><u>enp0s8</u> - Virtual Lan Adapter (Virtual / VirtualBox Hosts only)</dt>
  <dd>
   <br />
   An internal virtual lan adapter interface providing communications
   between virtualized clients and with the Host operating system.
   <br />
   <br />
   Host name: <b>deb-10-6-vir</b><br \>
   Host fqn: <b>deb-10-6-vir.virtual.lan</b><br />
   Host address: <b>172.20.2.254</b><br \>
   <ul>
   Network name: <b>virtual.lan</b><br \>
   Network address: <b>172.20.2.0</b><br \>
   Network mask: <b>255.255.252.0</b><br \>
   </ul>
  </dd>

 <dt><u>enp0s9</u> - Local Lan Adapter (Optional)</dt>
  <dd>
   <br />
   An Ethernet adapter, providing access to local network. 
   <br />
   <br />
   Host name: <b>deb-10-6-lcl</b><br \>
   Host fqn: <b>deb-10-6-lcl.local.lan</b><br />
   Host address: <b>10.0.2.254</b><br \>
   <ul>
   Network name: <b>local.lan</b><br \>
   Network address: <b>10.0.2.0</b><br \>
   Network mask: <b>255.255.252.0</b><br \>
   </ul>
  </dd>

 </dl>
</ul>
   
<hr />  

<p>
 <a name="InstallDeb"></a><b><u>Install Debian 10.6.0 DVD</u></b>
</p>

<ul>

 <p>
  <a name="download"></a><b><u>Download Debian 10.6.0 ISO</u></b>  
 </p>

 <ul> 
 <p>
  Go to the Debian release repository at  

    xhttp://www.debian.org/releases/stable/debian-installer/  

  and select an appropriate image for the download.  For the processor indicated 
  above, the <i>amd64-DVD-1</i> iso image is recommended.  

 </p>
 
 <p>
  <b>For example</b>: https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-10.6.0-amd64-DVD-1.iso  
  <i>ONLY</i> the first iso image in the 3-image DVD group is required if the 
  Internet is available during installation.  
 </p>
 </ul>
  
 <hr />

 <a name="installation"></a><b><u>Installation</u></b>
 <ul>
  <p>
   <b><u>Log-in as root</u></b>

   <ul>
   Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  
   </ul>
   
  </p>

  <p>
   The 
   <a href="https://www.linuxtechi.com/debian-10-buster-installation-guide/">
     Debian 10 (Buster) Installation Steps with Screenshots</a> 
   web page provides a visual step-by-step instruction for installing
   Debian 10 from the newly created ISO boot disk.

  </p>
  
  <p>
   When the <i><b>Choose Software to Install</b></i> screen appears. Select <b>only</b> the following item:  


   <ul><b>

    Standard system utilities  

   </b></ul>
   </p>

   <p>
    Press continue to complete the installation;  
   </p>

   <p>
    After performing 

   <ul><b>

    Step:8) Boot your newly installed system with Debian 10

   </b></ul>

   the system will be in console-mode. 
   <br />
   Sign-in as user <i>root</i> with the
   password created in the above installation.  
  </p>


 <hr />

 <a name="setup-util"></a><b><u>APT Setup and Additional Utilities</u></b>  

 <ul>
 <p>
  Edit the file <b>/etc/apt/sources.list</b>. Comment out the cd repository, as follows:  

    #deb cdrom:  

  </p>

  <p>
  Modify the following line in /etc/apt/sources.list  

    deb http://ftp.us.debian.org/debian/ buster main   

  </p>
  <p>
  and replace it with  

    deb http://ftp.us.debian.org/debian/ buster main contrib non-free  

  </p>
  <p>
  Update the apt cache  

    apt update
    apt upgrade  

  </p>
  </ul>

  <a name="utils"></a><b><u>Install utilities</u></b>  

  <ul>
   <p>

    apt install apt apt-utils apt-transport-https gpm gdebi nano sudo curl wget net-tools network-manager resolvconf ssh openssh-server  

   </p> 
   </ul>

   <p>
   <a name="sudo"></a><b><u>Create sudo users</u></b>  
   </p>
   
   <ul>
   <p>
    
    usermod -aG sudo <username>  

   </p>

   <p>
   <b>Reboot</b> to install the new software.  
   </p>
   
   </ul>
   
<hr />

   <p>
    <b><u>Login as user</u></b>
   </p>

   <ul>

   <p>
   <b>Log-in</b> with your user name (not <i>root</i>) and password.<br />
   </p>
    
  <p>
   Then login as a super-user with the <i>sudo</i> command.

    sudo -s

   This allows you to become <i>root</i> until the next <i>exit</i> command.
  </p>
    
 </ul>

 <hr />

 <a name="GPM"></a><b><u>About GPM Mouse</u></b>.
 <ul>
 <p>
 After logging-in, a mouse device may be displayed, if one is active.
 <br />
 </p>
 <p>
 The <i>GPM</i> mouse driver is enabled when the system is installed.  
 If there is no mouse installed, or you don't want to use a mouse,
 the <i>GPM</i> driver may be disabled.

    systemctl stop gpm.service
    systemctl disable gpm.serivce  

 </p>
 <p>
 To re-enable the <i>GPM</i> mouse driver,

    systemctl enable gpm.service
    systemctl start gpm.service

 </p>
 </ul>
</ul>

 <hr />
 
<a name="net-resolv"></a><b><u>Networking and Resolver</u></b>
<ul>

 <a name="netman"></a><b><u>Setup Network Manager</u></b>

 Edit the <b><i>/etc/NetworkManager/NetworkManager.conf</i></b> file and 
 change the managed setting to <b>true</b>.  

    [ifupdown]
    managed=true

<a name="">netadpt</a><b><u>Setup network adapters</u></b>

Edit the file <b><i>/etc/network/interfaces</i></b>, modify the <b>enp0s3</b> interface definition, and configure additional interfaces, as follows:

    source /etc/network/interfaces.d/*  
    
    auto lo  
    iface lo inet loopback  
    
    auto enp0s3  
    iface enp0s3 inet static  
         address 192.168.0.254  
         network 192.168.0.0  
         netmask 255.255.252.0  
         gateway 192.168.0.1  
              dns-nameserver 192.168.0.1  
              dns-nameserver 8.8.4.4  
              dns-search internet.lan  
    
    auto enp0s8  
    iface enp0s8 inet static  
         address 172.20.2.254  
         network 172.20.2.0  
         netmask 255.255.252.0  
    
    auto enp0s9  
    iface enp0s9 inet static  
         address 10.0.2.254  
         network 10.0.2.0  
         netmask 255.255.252.0  
    
<a name="hostdns"></a><b><u>Update the <i>hosts</i> file</u></b>

<p>
 Edit the local /etc/hosts file and modify the following ipV4 settings:

    127.0.0.1		localhost
    127.0.1.1		deb-10-6-ws.internet.lan
    
    192.168.0.254		deb-10-6-ws.internet.lan   deb-10-6-ws  
    172.20.2.254		deb-10-6-virt.virtual.lan
    10.0.2.254        deb-10-6-lcl.local.lan

</p>

<p>
Do not remove the <i>ipV6</i> settings - 
<i>firewalld</i> will not work properly if they are 
removed (a bug in iptables 1.8.2-4).
</p>

<a name="sethost"></a><b><u>Setup hostname</u></b>

<p>
 Edit the <i>/etc/hostname</i> file and set a 
 fully-qualified-name (fqn) for the host.  

    deb-10-6-ws.internet.lan  

</p>

<hr />

<a name="setresolv"></a><b><u>Setup IP Resolver</u></b>
<ul>
 <p>
  <a name="resolvpkg"></a><b><u>Install the <i>resolvconf</i> package</u></b>  
  <ul>
   <p>

    apt-get -y install resolvconf  

  </p> 
  </ul>
 </p>

 <p>
  <a name="resolvenb"></a><b><u>Enable and start <i>resolvconf</i></u></b>  
  <ul>
   <p>

    systemctl enable resolvconf.service
    systemctl start resolvconf.service

  </p> 
  </ul>
 </p>

 <a name="resolvdb"></a><u><b>Setup the <i>resolvconf</i> database</u></b>
 <ul>
 <p>
  <a name="resolvdbhd"></a><b><u>Create a <i>head</i> file</u></b>
  <ul>
   <p>
   Contents of the <i>resolv.conf.d/head</i> file are the first lines added 
   to the resolver automatically. It normally starts with a comment.
   Additional lines may be added following the comments.
   
    echo "# ewsdocker" >> /etc/resolvconf/resolv.conf.d/head

   </p>
  </ul>
 </p>

 <p>
  <a name="resolvdbbs"></a><b><u>Create a <i>base</i> file</u></b>
  <ul>
   <p>
   Contents of the <i>resolv.conf.d/base</i> file are always added to the resolver automatically,
   and immediately following the contents of the <i>resolv.conf.d/head</i> file.

    echo "nameserver 8.8.8.8" > /etc/resolvconf/resolv.conf.d/base
    echo "search internet.lan" >> /etc/resolvconf/resolv.conf.d/base

   These lines will appear after the contents of the <i>head</i> file in the
   dynamically created <i>resolv.conf</i> file.
   </p>
  </ul>
 </p>

 <p>
  <a name="resolvdbtl"></a><b><u>Create a <i>tail</i> file</u></b>
  <ul>
   Contents of the <i>resolv.conf.d/tail</i> file are added to the resolver automatically,
   and immediately following the contents of the <i>resolv.conf.d/base</i> file.

    echo "nameserver 8.8.8.8" > /etc/resolvconf/resolv.conf.d/tail

   These lines will appear after the contents of the <i>base</i> file in the
   dynamically created <i>resolv.conf</i> file.
  </ul>
 </p>

 <p>
  <a name="resolvren"></a><b><u>Enable Resolver to auto start on boot start-up</u></b>
  <ul>
   <p>

    systemctl enable systemd-resolved.service

   </p>
  </ul>
 </p>

 <p>
  <a name="resolvcom"></a><b><u>Update the <i>resolv.conf</i> file from the database settings</u></b>
  <ul>
   <p>

    resolvconf --enable-updates
    resolvconf -u

   Check the contents of the newly created <i>/etc/resolv.conf</i> (should be
   pointing to <i>/run/resolv.conf</i>). Then check the output of

    cat /run/resolv.conf

   </p>
  </ul>
 </p>

 </ul>

 <p>
 <b><u>Reboot</u></b>.  
 <ul>
 <p>
 Install the software configuration changes and start the resolver.
 </p>
 </ul>
 </p>

</p>
 
 </ul>
</ul>

 <hr />
 <br />
 
<a name="storage"></a><b><u>Storage Drives</u></b>
<ul>

<a name="storadd"></a><b><u>Install additional storage drives</u></b>.

<ul>

 <p>
 If additional storage drives need to be installed, follow the steps outlined in 
    <a href="./LinuxDiskDriveInstallation.md">Linux Disk Drive Installation</a>
 before proceeding to the next step.
 </p>
</ul>

</ul>

 <hr />
 <br />
 
<a name="firewall"></a><b><u>Firewalls</u></b>
<ul>


<a name="nftables"></a><b><u>Install the <i>nftables</i> firewall</u></b>.

<ul>

 <p>
  Check that the proper kernel modules are present.
  
    modprobe nf_tables
    echo $?

   If the result is not 0, the kernel modules are not present.

 </p>

 <p>

  <a name="nftstrat"></a>
  <dl>
  <dt><u>nftables strategies</u></dt>
   <dd>
   <br />
   The approach chosen runs both the <i>nftables</i> and 
   <i>iptables</i> systems together. This requires the
   removal of <i>firewalld</i> in favor of the <i>nftables</i> 
   system in its place.<br />
   <br />
   To do this successfully, the <i>nftables</i> rulesets must
   
   <ul>
   <li>be backwards compatible to tools using <i>iptables</i>;</li>
   <li>replace <i><u>inet</u></i> table with 
   an <i><u>ip</u></i> and <i><u>ipv6</u></i> table;</li>
   <li>name all chains exactly as in <i>iptables</i>: 
   <b>INPUT</b>, <b>OUTPUT</b> & <b>FORWARD</b>;</li>
   <li>start the <i>nftables</i> firewall (<i>systemd</i>) 
   prior to starting <i>iptables</i>.</li>
   </ul>
   
   <br />
   This approach will allow <i>iptables</i>-dependent applications to continue
   to operate, as long as the conditions above are adhered to.
   </dd>
  </dl>

 </p>
 
 <hr />

 <ul>
 
  <p>
  Stop and remove the <i>firewalld</i> package.

    systemctl stop firewalld.service
    systemctl disable firewalld.service
    apt-get remove -y firewalld

  </p>

  <p>
  Install the <i>nftables</i> package.
  
    apt-get install -y nftables

  </p>

  <p>
   Rename the current /etc/nftables.conf configuration file to /etc/nftables.conf.orig<br />

    mv /etc/nftables.conf /etc/nftables.conf.orig
    
   </p>

   <p>
   Create an empty /etc/nftables.conf configuration file<br />

    touch /etc/nftables.conf

   </p>

   <p>
   Copy the following block to the <b>/etc/nftables.conf</b> file:<br />

    #!/usr/sbin/nft -f
    flush ruleset
    # IPv4
    table ip filter {
        chain INPUT {
            type filter hook input priority 0; policy drop;
            # accept any localhost traffic
            iif lo accept
            # accept traffic originated from us
            ct state established,related accept
            tcp dport { http, https, ssh, 53, 43, 8000 } accept
         }
        chain FORWARD {
            type filter hook forward priority 0; policy drop;
         }
        chain OUTPUT {
            # allow all outwards traffic
            type filter hook output priority 0; policy accept;
         }
     }
    # IPv6
    table ip6 filter {
        chain INPUT {
            type filter hook input priority 0; policy drop;
            # accept any localhost traffic
            iif lo accept
            # accept traffic originated from us
            ct state established,related accept
            # accept neighbour discovery otherwise connectivity breaks
            icmpv6 type { nd-neighbor-solicit, echo-request, nd-router-advert, nd-neighbor-advert } accept
         }
        chain FORWARD {
            type filter hook forward priority 0; policy drop;
         }
        chain OUTPUT {
            # allow all outwards traffic
            type filter hook output priority 0; policy accept;
         }
     }

  </p>

  <p>
   Enable and start 
  
    systemctl enable nftables
    systemctl start nftables

  </p>

 </ul>

</ul>

<hr />

<a name="fwalld"></a><b><u>Setup FirewallD</u></b>.

 <ul>
 <p>
 If <i>firewalld</i> is being installed as the firewall service, 
 follow the steps outlined in 
 <ul>
    <a href="./Debian10-Firewalld-Install.md">
       Debian 10 + FirewallD</a>
 </ul>
 <br />
 before proceeding to the next step.
 </p>
</ul>

</ul>

 <hr />
 <br />
 
<b><u>Docker-CE</u></b>
<ul>

<a name="dckrce"></a><b><u>Install Docker-CE 19</u></b> (optional).
<ul>

 <p>
   If installing Docker-CE, follow the instructions in the steps outlined in 
   <ul>
    <a href="./Debian10-Docker19-CE-NFT.md">
       Installing Docker-CE on Debian 10.6.0 (+) and nftables firewall</a>
   </ul>
 <br />
 before proceeding to the next step.
 </p>
 
</ul>

</ul>

 <hr />
 <br />
 
<a name="GUI"></a><b><u>GUI Desktop</u></b>
<ul>


<a name="guimouse"></a><b><u>Disable GPM Mouse</u></b>.
 <ul>
 <p>
 The <i>GPM</i> mouse driver is enabled when the system is installed.  
 Before installing the <i>X-11 Server</i>, the <i>GPM</i> driver 
 should be disabled, allowing the <i>X-11</i> mouse system to take over.

    systemctl stop gpm.service
    systemctl disable gpm.serivce  

 </p>
 <p>
 To re-enable the <i>GPM</i> mouse driver,

    systemctl enable gpm.service
    systemctl start gpm.service

 </ul>
<hr />
 <br />

<a name="guix11"></a><b><u>Install X-11 Server</u></b> (optional).
<ul>

    apt install xorg chameleon-cursor-theme comixcursors-lefthanded comixcursors-lefthanded-opaque comixcursors-righthanded comixcursors-righthanded-opaque  
    reboot  

</ul>
<hr />
 <br />

<a name="guilxde"></a><b><u>Install LXDE desktop</u></b> (optional).
<ul>
 <p>
 <b>NOTE:</b>
 <ul>
  <i>X-11 Server</i> <i>MUST</i> be installed first.
 </ul>

 <ol>
  <li>Install the <b>Lightweight X-11 Desktop Environment</b>, <b>LXDE</b> (installs <i>openbox</i> and <i>lightdm</i>)  

      apt-get install lxde  
      reboot  

  </li>  
  <li>  
    At the <b>LightDM</b> login manager, change the Desktop type from <i><b>Default xsession</b></i> to <i><b>LXDE</b></i>  
  </li>  
 </ol>  

</ul>
</ul>

 <hr />
 <br />
 
<a name="guiend"></a><b><u>Complete Desktop Installation</u></b>
<ul>

<a name="vbox"></a><b><u>Install VirtualBox Client</u></b> (VirtualBox Guests only).
<ul>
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

 </ul>

 <hr />
 <br />

<a name="googlechrome"></a><b><u>Install the <b>Google Chrome</b> browser</u></b>
<ul>

cd to the download directory and run the following command:

    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

Install the downloaded file

    gdebi google-chrome*.deb

Cleanup.

    rm *.deb

</ul>
</ul>

<hr />

<a name="conmode"></a><b><u>Console Display Mode</u></b>
<br />

 <ul>
 <a name="conmulti"></a><b><u>Switch to Console Mode</u></b>  
  <ul>

    systemctl set-default multi-user.target  
    reboot

   </ul>

 <a name="congui"></a><b><u>Switch to Graphical Mode</u></b>  
  <ul>

    systemctl set-default graphical.target  
    reboot

  </ul>
 </ul>
 
<hr />

<a name="intel-one"></a><b><u>Intel oneAPIBase Toolkit (Optional)</u></b><br />  
<br />  

 <ul>

 <a name="i1key"></a><b><u>Remove any installed oneAPIBase Toolkit Artifacs</u></b>  
  <ul>

    apt autoremove intel-hpckit intel-basekit  

   </ul>

 <a name="i1key"></a><b><u>Install the Intel repository public key</u></b>  
  <ul>

    wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB  
    apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
    rm GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB

   </ul>

 <a name="i1repo"></a><b><u>Add the Intel repository</u></b>  
  <ul>

    add-apt-repository "deb https://apt.repos.intel.com/oneapi all main"  
    apt-get update

  </ul>

 <a name="i1repo"></a><b><u>Install the Base Toolkit</u></b>  
  <ul>

    apt install -y intel-basekit

  </ul>

  <hr />
 <a name="i1pkg"></a><b><u>List Repository Contents</u></b><br />
 <br />  
  <ul>

 <a name="i1all"></a><b><u>List All Packages</u></b>  
  <ul>

    apt-cache pkgnames intel  

  or  

    apt-cache pkgnames intel | grep kit$  


  </ul>

 <a name="i1pkg"></a><b><u>List Toolkit Packages</u></b>  
  <ul>

    apt-cache pkgnames intel | grep kit | grep -v runtime

  </ul>

 <a name="i1alone"></a><b><u>List Standalone Components</u></b>  
  <ul>

    apt-cache pkgnames intel | grep intel-oneapi | grep -v intel-oneapi-runtime

  </ul>

 <a name="i1alonerun"></a><b><u>List Runtime Library Packages</u></b>  
  <ul>

    apt-cache pkgnames intel | grep intel-oneapi-runtime

  </ul>

  </ul>
 </ul>
 
<hr />
<hr />

<a name="resources"></a>
<table border=0>  
  <caption><b><u>Resources</u></b></caption>  

 <tr>  
  <th colspan=3>  
   &nbsp;
   <p>
   <a name="deb10"></a><u>Debian 10 Installation</u>
   </p>
   &nbsp;
  </th>  
 </tr>  

  <tr>
    <td><a href="https://www.howtoforge.com/tutorial/debian-minimal-server/">How to install a Debian 10 (Buster) Minimal Server</a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://www.howtoforge.com">Howto Forge</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://www.tecmint.com/install-debian-10-minimal-server/">How to Install a Debian 10 (Buster) Minimal Server</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.tecmint.com">TechMint</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://wiki.ros.org/docker/Tutorials/GUI">
   Using GUI's with Docker</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.ros.org/docker/Tutorials">Docker Tutorials</a></td>  
  </tr>  

  <tr>  
   <td colspan=3>  
   &nbsp;
   </td>  
  </tr>  

  <tr>  
   <td><a href="https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit.html">
   Intel® oneAPI Base Toolkit - Cross Architecture</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://software.intel.com">Intel Software</a></td>  
  </tr>  

  <tr>  
  <th colspan=3>
  <hr />
  <p>
  <a name="deb10net"></a><u>Debian 10 Network Installation and Setup</u>
  </p>
  &nbsp;
  </th>  
 </tr>  

 <tr>  
 <td><a href="https://packages.debian.org/buster/resolvconf">
        Debian -- Details of package <i>resolvconf</i> in <i>buster</i></a></td>  
 <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
 <td><a href="https://packages.debian.org">Debian -- Packages</a></td>  
 </tr>  

 <tr>  
 <td><a href="https://www.ricmedia.com/set-permanent-dns-nameservers-ubuntu-debian-resolv-conf/">
        Set permanent DNS nameservers on Ubuntu/Debian with resolv.conf</a></td>  
 <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
 <td><a href="https://www.ricmedia.com">Ricmedia Tech Tutorials</a></td>  
 </tr>  

 <tr>  
 <td><a href="https://vitux.com/network-configuration-in-debian/">
  Network Configuration in Debian 10</a></td>  
 <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
 <td><a href="https://vitux.com">Vitux</a></td>  
 </tr>  

  <tr>  
  <td><a href="https://www.tecmint.com/set-permanent-dns-nameservers-in-ubuntu-debian/">
   How To Set Permanent DNS Nameservers in Ubuntu and Debian</a></td>  
  <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
  <td><a href="https://www.tecmint.com">TecMint</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://www.tecmint.com/resolve-temporary-failure-in-name-resolution/">
   How to Resolve "Temporary failure in name resolution" Issue</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.tecmint.com">TecMint</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://www.linode.com/docs/guides/control-network-traffic-with-iptables/">Controlling Network Traffic with iptables - A Tutorial
</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.linode.com/">The Developer
Cloud Simplified</a></td>  
  </tr>  

  <tr>  
   <td colspan=3>  
   &nbsp;
   </td>  
  </tr>  

  <tr>  
   <td><a href="https://www.tripwire.com/state-of-security/devops/psa-beware-exposing-ports-docker/">
   PSA: Beware of Exposing Ports in Docker</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.tripwire.com/state-of-security">The State Of Security</a></td>  
  </tr>  

  <tr>  
  <td><a href="https://medium.com/server-guides/configure-the-firewall-for-hosting-with-docker-89c66d1d848">
  Configure the firewall for hosting with Docker</a></td>  
  <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
  <td><a href="https://medium.com/server-guides">Server Guides</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://github.com/pitkley/dfw">
   DFW - Docker Firewall Framework in Rust</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://github.com/pitkley/dfw">
   DFW - Docker Firewall Framework in Rust</a></td>  
 </tr>  

  <tr>  
  <td><a href="https://lib.rs/crates/dfw">
   DFW - Docker Firewall Framework in Rust</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://lib.rs">Lib.rs</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://github.com/pitkley/dfw/blob/master/docs/GETTING-STARTED-nftables.md">
   Getting started - nftables firewall backend</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://github.com/pitkley/dfw">
   DFW - Docker Firewall Framework in Rust</a></td>  
  </tr>  

  <tr>  
   <th colspan=3>  
   <hr />
   <p>
    <a name="deb10nft"></a><u>Debian 10 nftables</u>
   </p>
   &nbsp;
  </th>  
  </tr>  

  <tr>  
   <td><a href="https://ehlers.berlin/blog/nftables-and-docker/">debian, docker and nftables</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://ehlers.berlin/">Ehlers.Berlin</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://www.liquidweb.com/kb/how-to-install-nftables-in-ubuntu/">How To Install nftables In Ubuntu</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.liquidweb.com">Liquid Web Knowledge Base</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources">Building and installing nftables from sources</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.nftables.org">nftables Wiki</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://gist.github.com/goll/bdd6b43c2023f82d15729e9b0067de60">Docker nftables configuration for Debian 10</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://gist.github.com">GitHub Gist</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://www.gaelanlloyd.com/blog/migrating-debian-buster-from-iptables-to-nftables/">Migrating Debian Buster from iptables to nftables</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://www.gaelanlloyd.com">Gaelan Lloyd Blog</a></td>  
  </tr>  

  <tr>  
   <td><a href="http://forums.debian.net/viewtopic.php?f=16&t=143876&sid=e79581afc3f5a1f85e65b58cbe72de09">Howto: Set up a basic nftables firewall (Buster)</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="http://forums.debian.net">Debian User Forums</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://home.regit.org/netfilter-en/nftables-quick-howto/">Nftables quick howto</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://home.regit.org">To Linux and beyond</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://github.com/devkid/nftables-systemd">nftables-systemd</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://github.com">GitHub</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://linoxide.com/firewall/configure-nftables-serve-internet/">How to Configure nftables Successor of iptables</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://linoxide.com">LinOxide</a></td>  
  </tr>  

  <tr>  
   <th colspan=3>  
   <hr />
   <p>
   <a name="deb10sec"></a><u>Debian 10 Security</u>
   </p>
   &nbsp;
  </th>  
  </tr>  

  <tr>  
   <td><a href="https://l3net.wordpress.com/2014/04/16/how-to-restrict-a-login-shell-using-linux-namespaces/">Securing a Web Server Using a Linux Namespaces Sandbox</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://l3net.wordpress.com">Layer 3 Networking Blog</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://l3net.wordpress.com/tag/firewall/">How to Restrict a Login Shell Using Linux Namespaces
</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://l3net.wordpress.com">Layer 3 Networking Blog</a></td>  
  </tr>  

  <tr>  
   <th colspan=3>  
   <hr />
   <p>
   <a name="deb9inst"></a><b><u>Debian 9 Desktop Installation</u></b>
   </p>
   &nbsp;
  </th>  
  </tr>  

  <tr>  
   <td><a href="https://wiki.lxde.org/en/Main_Page">Welcome to the LXDE Wiki</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.lxde.org">LXDE Wiki</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://wiki.debian.org/Xfce">How to install Xfce</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.debian.org/">Debian Wiki</a></td>  
  </tr>  

  <tr>  
   <th colspan=3>  
   <hr />
   <p>
   <a name="deb9net"></a><u>Debian 9 Network Setup</u>
   </p>
   &nbsp;
  </th>
  </tr>  

  <tr>  
   <td><a href="https://wiki.debian.org/NetworkConfiguration">NetworkConfiguration</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.debian.org">Debian Wiki</a></td>  
  </tr>  

  <tr>  
   <td><a href="https://wiki.debian.org/NetworkManager">NetworkManager</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://wiki.debian.org">Debian Wiki</a></td>  
  </tr>  

  <tr>  
   <td><a href="http://www.firewalld.org/documentation/howto/open-a-port-or-service.html">
   FirewallD -- Open a Port or Service</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="http://www.firewalld.org">FirewallD</a></td>  
  </tr>  

  <tr>  
   <th colspan=3>  
   <hr />
   <p>
   <a name="deb9intnet"></a><u>Debian 9 Internet</u>
   </p>
   &nbsp;
  </th>  
  </tr>  

  <tr>  
   <td><a href="https://linuxconfig.org/google-chrome-web-browser-installation-on-debian-9-stretch-linux">Google Chrome Web Browser Installation</a></td>  
   <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
   <td><a href="https://linuxconfig.org">LinuxConfig.ORG</a></td>  
  </tr>  

</table>  

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Debian9-Docker18-UserNs](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs)  

</body>
