### Enable Docker-CE v.17 User-Namespaces on Debian 9
<table border=1>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>
      <ul>This document applies to <b>Docker version 17.09</b> through <b>17.12</b> on <b>Debian 9</b>.
<br>
<br>
For <b>Docker Version 18.01 or newer</b>, goto the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs">Enable Docker v.18 User-Namespaces on Debian 9.4</a> Wiki page.
      </ul> 
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>  

#### Enable user namespace remapping  
<table border=1>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>After following this procedure, previously downloaded images and/or created containers will <b>NO LONGER</b> be available.  They may be restored by changing the name of <b>/etc/docker/daemon.json</b> and then rebooting, at the cost of subordinate namespaces no longer being available.
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>

For a detailed discussion of how **Linux and Docker User-Namespaces** works, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">Linux LXC and Docker User Namespaces Resources</a> wiki page.  

In particular, <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a>, at <a href="https://www.jujens.eu/">Jujens Blog</a>, is an excellent reference.  
______  

The following procedure appears to work, and is use on _Debian 9.2 using docker-ce 17.09_, and on _Debian 9.3 using docker-ce versions 17.10 and 17.12_:

**1. Edit the file /etc/docker/daemon.json**

Add the following:  

    {  
        “userns-remap”: “user-name”  
    }  

where _user-name_ is the user being added to _subuid_ and _subgid_.

Note: Use comma (,) to separate entries in daemon.json.

**2. Configure subordinate user identifiers**  

Edit the file **/etc/subuid** and add user id's to be mapped, as shown below.  

The format of the **/etc/subuid** file is  

    user-name:user-id:count  

For example,  

    jay:1000:1  
    jay:100000:65536  

**3. Configure subordinate group identifiers**  

Edit the file **/etc/subgid** and add user group id's to be mapped, as shown below.  

The format of the **/etc/subgid** file is  

    user-name:group-id:count  

For example,  

    jay:1002:65536  
    jay:100000:65536  

where <i>1002</i> is the <i>group-id of the <b>docker</b> group</i>, instead of the <b>user-group</b> id.  

**4. Reboot to install the changes.**  

______  

#### Test user-remapping  

Login as a **user** for the following tests

**1. Download and start a simple command-shell container**

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

**2. At the # prompt, create a file** 

    touch /testdir/testfile  

**3. Check ownership of the file**  

    ls -l /testdir/testfile  
    ls -ln /testdir/testfile  

The first output should show ownership by **root:root**, and the second output should show ownership by **1:1**.  

**4. Exit the docker container (exit)**  

Check the file ownership of the newly created **/tmp/testfile**  

    ls -l /tmp/testfile  
    ls -ln /tmp/testfile  

the first output should show ownership by **user-name:docker-group**, and the second output should show ownership by **user-id:docker-group-id**.  

For the examples above, the output should show owned by **jay:docker** and **1000:1002**.  

____  

For additional information about <b>Docker</b> <i>user namespace</i>s or Linux LXC <i>user namespace</i>s, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">Linux LXC and Docker User Namespaces Resources</a> wiki page.  

____  
[Debian9-Docker17-CE&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker17-CE)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/ewsdocker.github.io/wiki)  

