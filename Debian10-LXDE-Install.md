<h2><b><u>Debian 10 + LXDE Desktop</u></b></h2>  

<ul>
 <b>November 19, 2020.</b> 
</ul>

<hr />

<p>
 Refer to the resources listed at the end of this document for a list 
 of additional resources and articles.  
</p>

<p>  
 In the following discussion, the computer is an <b>AMD-64</b> Quad-core CPU 
 desktop system with 16 GB memory and 2 network adapters.  
</p>

<p>
 The system will be configured as a desktop workstation platform with 2 network adapters:
 
<ul>
 
 <dl>
 
 <dt><u>enp0s3</u> - Internet Lan Adapter</dt>
  <dd>
   <br />
   The global Internet interface. All Internet traffic passes through here.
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

 <br \>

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

 </dl>
</ul>
   
<hr />  

<p>
 <b><u><h2>Install Debian 10.6.0 DVD</h2></u></b>
</p>

<ul>

 <p>
  <b><u>Download Debian 10.6.0 ISO</u></b>  
 </p>

 <ul> 
 <p>
  Go to the Debian release repository at  

    http://www.debian.org/releases/stable/debian-installer/  

  and select an appropriate image for the download.  For the processor indicated 
  above, the <i>amd64-DVD-1</i> iso image is recommended.  

 </p>
 
 <p>
  <b>For example</b>:  

    https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-10.6.0-amd64-DVD-1.iso  

  <i>ONLY</i> the first iso image in the 3-image DVD group is required if the Internet is available
  during installation.  

 </p>
 </ul>
  
 <hr />

 <b><u>Installation</u></b>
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

 </ul>

 <hr />

 <b><u><h2>APT Setup and Additional Utilities</h2></u></b>  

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

  <b><u>Install utilities</u></b>  

  <ul>
   <p>

    apt install apt apt-utils apt-transport-https gpm gdebi nano sudo curl wget net-tools network-manager resolvconf ssh openssh-server  

   </p> 
   </ul>

   <p>
   <b><u><h2>Create sudo users</h2></u></b>  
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
    
<b><u><h2>Edit the local /etc/hosts file</h2></u></b>  
and modify the following ipV4 settings:

    127.0.0.1		localhost
    127.0.1.1		deb-10-6-ws.internet.lan
    
    192.168.0.254		deb-10-6-ws.internet.lan   deb-10-6-ws  
    172.20.2.254		deb-10-6-virt.virtual.lan  deb-10-6-virt

Do not remove the ipV6 settings - firewalld will not work properly if they are removed (a bug in iptables 1.8.2-4).

<b><u>Edit the <i>/etc/hostname</i> file</u></b>
<p>
 Set a fully-qualified-name (fqn) for the host.  
 The Debian server will parse out the domain automatically  

    deb-10-6-ws.internet.lan  

</p>

<hr />

<b><u>Setup IP Resolver</u></b>
<ul>
 <p>
  <b><u>Install the <i>resolvconf</i> package</u></b>  
  <ul>
   <p>

    apt-get -y install resolvconf  

  </p> 
  </ul>
 </p>

 <p>
  <b><u>Enable and start <i>resolvconf</i></u></b>  
  <ul>
   <p>

    systemctl enable resolvconf.service
    systemctl start resolvconf.service

  </p> 
  </ul>
 </p>

<!--
 <p>
  <b><u>Create <i>/etc/resolv.conf</i></u></b>
  <ul>
   <p>
   After a restart, the contents of <i>/etc/resolv.conf</i> will be copied
   to <i>/etc/resolvconf/resolv.conf.d/original</i> before changing
   <i>/etc/resolv.conf</i> to a link to the <i>run/resolv.conf</i> file.

    rm /etc/resolv.conf
    ln -s /etc/resolvconf/run/resolv.conf /etc/resolv.conf

   </p>
  </ul>
 </p>
-->

 <u><b>Setup the <i>resolvconf</i> database</u></b>
 <ul>
 <p>
  <b><u>Create a <i>head</i> file</u></b>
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
  <b><u>Create a <i>base</i> file</u></b>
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
  <b><u>Create a <i>tail</i> file</u></b>
  <ul>
   Contents of the <i>resolv.conf.d/tail</i> file are added to the resolver automatically,
   and immediately following the contents of the <i>resolv.conf.d/base</i> file.

    echo "nameserver 8.8.8.8" > /etc/resolvconf/resolv.conf.d/tail

   These lines will appear after the contents of the <i>base</i> file in the
   dynamically created <i>resolv.conf</i> file.
  </ul>
 </p>

 <p>
  <b><u>Enable Resolver to auto start on boot start-up</u></b>
  <ul>
   <p>

    systemctl enable systemd-resolved.service

   </p>
  </ul>
 </p>

 <p>
  <b><u>Update the <i>resolv.conf</i> file from the database settings</u></b>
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
 <b>Reboot</b> to install the changes.  
 </p>

</p>
</ul>
 
<hr />

<b><u>Install additional storage drives</u></b>.

<ul>

 <p>
 If additional storage drives need to be installed, follow the steps outlined in 
    <a href="./LinuxDiskDriveInstallation.md">Linux Disk Drive Installation</a>
 before proceeding to the next step.
 </p>
</ul>

<hr />

<b><u>Install the <i>nftables</i> firewall</u></b>.

<ul>

 <p>
  Check that the proper kernel modules are present.
  
    modprobe nf_tables
    echo $?

   If the result is not 0, the kernel modules are not present.

 </p>

 <p>

  <dl>
  <dt><u>nftables</u></dt>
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
   <li><i>systemd</i> must start the <i>nftables</i> 
   firewall prior to starting <i>iptables</i>.</li>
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

<b><u>Setup FirewallD</u></b>.  

 <dl>
 <dt><b>Note:</b></dt> 
  <dd>
   <p>
   Do Not install <i>firewalld</i> if you have performed the procedure above
   (<i>Install the nftables firewall</i>) or you will be running 2 
   competing firewalls, and things won't work as expected.
   </p>
  <dd>

 <dt><b>Note:</b></dt> 
  <dd>
   <p>
   The current release of <i>iptables 1.8.2-4</i>, in the <i>buster main</i> 
   repository has a logic flaw (a.k.a. bug) that can keep the <i>iptables</i>-based firewall 
   from running properly. This has been corrected jn <i>iptables 1.8.3</i>.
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

<b>Install and Enable <i>firewalld</i></b>  

    apt-get -y install firewalld  
    systemctl enable firewalld.service  
    systemctl start firewalld.service  

Open some ports.  

    firewall-cmd --zone=public --permanent --add-service=http  
    firewall-cmd --zone=public --permanent --add-service=https  
    firewall-cmd --zone=public --permanent --add-port=8000/tcp  
    firewall-cmd --reload  

<b>Reboot</b> and check the firewall status:  

    #firewall-cmd --zone=public --list-all  
    
    public (default, active)  
    interfaces: enp0s3 enp0s8 enp0s9  
    sources:  
    services: http https ssh  
    ports: 8000/tcp  
    masquerade: no  
    forward-ports:  
    icmp-blocks:  
    rich rules:  

<hr />

<b><u>Install Docker-CE</u></b> (optional).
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

<hr />

<b><u>Disable GPM Mouse</u></b> (optional).
<br />
<br />
 The <i>GPM</i> mouse driver is enabled when the system is installed.  
 Before installing the <i>X-11 Server</i>, the <i>GPM</i> driver 
 should be disabled, allowing the <i>X-11</i> mouse system to take over.

    systemctl stop gpm.service
    systemctl disable gpm.serivce  

 To re-enable the <i>GPM</i> mouse driver,

    systemctl enable gpm.service
    systemctl start gpm.service

<hr />

<b><u>Install X-11 Server</u></b> (optional).

    apt install xorg chameleon-cursor-theme comixcursors-lefthanded comixcursors-lefthanded-opaque comixcursors-righthanded comixcursors-righthanded-opaque  
    reboot  

<hr />

<b><u>Install LXDE desktop</u></b> (optional).
<br />
 <b>NOTE:</b>
 <ul>
 <i>X-11 Server</i> <i>MUST</i> be installed first.<br /><br />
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

<hr />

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

<hr />

<b><u>Install the <b>Google Chrome</b> browser</u></b>

cd to the download directory and run the following command:

    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

Install the downloaded file

    gdebi google-chrome*.deb

Cleanup.

    rm *.deb

Reboot.

<hr />

<b><u>Switching to Console Mode</u></b>  

    systemctl set-default multi-user.target  
    reboot

<b><u><h2>Switching to GUI Mode</h2></u></b>  

    systemctl set-default graphical.target  
    reboot

<hr />
<hr />

<table>  
  <caption><b><u>Resources</u></b></caption>  
 <tr>  
  <th colspan=3>  
   &nbsp;
   <p>
   <u>Debian 10 Installation</u>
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
  <th colspan=3>
   <hr />
   <p>
    <u>Debian 10 Network Installation and Setup</u>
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
    How to Resolve “Temporary failure in name resolution” Issue</a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://www.tecmint.com">TecMint</a></td>  
  </tr>  

  <tr>  
    <th colspan=3>  
   <hr />
   <p>
      <u>Debian 10 nftables</u>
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
      <u>Debian 9 Desktop Installation</u>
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
      <u>Debian 9 Network Setup</u>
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
    <td><a href="http://www.firewalld.org/documentation/howto/open-a-port-or-service.html">FirewallD – Open a Port or Service</a></td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="http://www.firewalld.org">FirewallD</a></td>  
  </tr>  

  <tr>  
    <th colspan=3>  
   <hr />
   <p>
      <u>Debian 9 Internet</u>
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
