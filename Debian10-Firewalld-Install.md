<h2><b><u>Debian 10 + FirewallD</u></b></h2>  

<ul>
 <b>November 26, 2020.</b> 
</ul>

<hr />

<b><u>Setup FirewallD</u></b>.  

 <dl>
 <dt><b>Note:</b></dt> 
  <dd>
   <p>
   Do Not install <i>firewalld</i> if you have installed
   the <i>nftables</i> firewall or you will be running 2 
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

