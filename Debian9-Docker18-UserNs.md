### Enable Docker v.18 User-Namespaces on Debian 9.4  

<table border=0>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>
      <ul>This document applies to <b>Docker version 18.01</b>, and newer, on <b>Debian 9</b>.
<br>
<br>
For <b>Docker Version 17</b>, goto the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker17-UserNs">Enable Docker v.17 User-Namespaces on Debian 9</a> Wiki page.
      </ul> 
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>  

For a detailed discussion of how **Linux and Docker User-Namespaces** works, refer to the _Resources_ list at the end of this document.  

<hr>  

#### Enable Docker User-Namespaces  

<table border=0>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>  
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>After following this procedure, previously downloaded images and/or created containers will
        <center><b>NO LONGER</b></center>
        be available with docker images or docker ps -a.</b>  
        They may be restored by changing the name of 
        <center><b>/etc/docker/daemon.json</b></center>
        and then rebooting, at the cost of subordinate namespaces no longer being available.
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>

**Perform the following steps**:

**1. Login as root**  

<ul>  
Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  
</ul>  

**2. Enable user-namespaces**  

**Debian 9** ships with _user-namespaces_ included in the kernel, but it is not enabled by default on older distributions.  The following line will show the current status:

    /sbin/sysctl kernel.unprivileged_userns_clone  

If the value is 0 (zero), execute the following 2 lines to enable the _unprivileged user-namespaces_ and reload /proc:  

    /sbin/sysctl -w kernel.unprivileged_userns_clone=1  
    service procps restart  

**3. Create docker remap user**:

    adduser --no-create-home --disabled-password --disabled-login dockremap  
    usermod -L -e1 dockremap  

**4. Edit the file /etc/docker/daemon.json**

Add the following:  

    {  
        “userns-remap”: “user-name”  
    }  

where "user-name" is a user in the _/etc/passwd_ file.

Note: Use comma (,) to separate entries in daemon.json.

**5. Configure subordinate user identifiers**  

Edit the file **/etc/subuid** and add user id's to be mapped, as shown below, if they don't already exist.  

The format of the **/etc/subuid** file is  

    user-name:user-id:count  

For example,  

    jay:1000:1  
    jay:100000:65536  

The first line maps the **root** user in the _docker container_ to user id **1000** in the _docker host_ (refer to <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a> for an explanation).

**6. Configure subordinate group identifiers**  

Edit the file **/etc/subgid** and add user group id's to be mapped, as shown below, if they don't already exist.  

The format of the **/etc/subgid** file is  

    user-name:group-id:count  

For example,  

    jay:1001:65536  
    jay:100000:65536  

where <i>1001</i> is the <i>group-id of the <b>docker</b> group</i>, instead of the <b>user-group</b> id (refer to <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a> for an explanation).

**5. Reboot**  

<hr>  

#### Test user-remapping


**1. Download and start a simple command-shell container**

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

**2. At the # prompt, create a file** 

    touch /testdir/testfile  

**4. Check ownership of the file**  

    ls -l /testdir/testfile  
    ls -ln /testdir/testfile  

The first output should show ownership by **root:root**, and the second output should show ownership by **1:1**.  

**5. Exit the docker container (exit)**  

Check the file ownership of the newly created **/tmp/testfile**  

    ls -l /tmp/testfile  
    ls -ln /tmp/testfile  

the first output should show ownership by **user-name:docker-group**, and the second output should show ownership by **user-id:docker-group-id**.  

For the examples above, the output should show owned by **jay:docker** and **1000:1001**.  

____  

**Disable user-namespace remapping for a container**

To disable the Docker user namespace remapping on a container basis, add the following flag to the **docker create**, **docker run** and/or **docker exec** commands:

    --userns=host  

For additional information about <b>Docker</b> <i>user namespace</i>s or Linux LXC <i>user namespace</i>s, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">Linux LXC and Docker User Namespaces Resources</a> wiki page.

<table>
  <caption><h3>Resources</h3></caption>
  <tr>
    <th colspan=3>
      <br>
      Docker User Namespaces
      <br>
    </th>
  </tr>

  <tr>
    <td><a href="https://docs.docker.com/engine/security/userns-remap/"><b>Isolate containers with an user namespace</b></a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://docs.docker.com">Docker Docs</a></td>
  </tr>

  <tr>
    <td><a href="https://www.linux.com/news/understanding-and-securing-linux-namespaces"><b>Understanding and Securing Linux Namespaces</b></a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://www.linux.com">LiNUX.COM</a></td>
  </tr>

  <tr>
    <td><a href="https://www.linux.com/blog/learn/2017/8/hardening-docker-hosts-user-namespaces">Hardening Docker Hosts With User Namespaces</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://www.linux.com/">Linux.com</a></td> 
  </tr>

  <tr>
    <td><a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://www.jujens.eu">Jujens Blog</a></td>  
  </tr>

  <tr>
    <td><a href="https://lwn.net/Articles/528078/">Namespaces in operation, part 1: namespaces overview</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://lwn.net/">LWN.net</a></td>  
  </tr>

  <tr>
    <td><a href="https://coderwall.com/p/s_ydlq/using-user-namespaces-on-docker">Using User Namespaces on Docker</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://coderwall.com/">Coderwall</a></td> 
  </tr>

  <tr>
    <th colspan=3>
      <br>
      Linux User and Network Namespaces
      <br>
    </th>
  </tr>

  <tr>
    <td><a href="https://lwn.net/Articles/673597/"><b>Controlling access to user namespaces</b></a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://lwn.net">LWN.net</a></td>
  </tr>

  <tr>
    <td><b><a href="https://unix.stackexchange.com/questions/303213/how-to-enable-user-namespaces-in-the-kernel-for-unprivileged-unshare">How to enable user_namespaces in the kernel</a></b></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://unix.stackexchange.com">Unix & Linux Stack Exchange</a></td>
  </tr>
  
  <tr>
    <td><a href="https://stgraber.org/2014/01/17/lxc-1-0-unprivileged-containers/">Introduction to unprivileged containers</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://stgraber.org">Stephane Graber's Website</a></td>
  </tr>
  
  <tr>
    <td><a href="https://endocode.com/blog/2016/01/22/linux-containers-and-user-namespaces/">Linux containers and user namespaces – Part 1</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://endocode.com">_ENDOCODE</a></td>
  </tr>

  <tr>
    <td><a href="https://myles.sh/configuring-lxc-unprivileged-containers-in-debian-jessie/">Configuring Unprivileged LXC containers in Debian Jessie</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://myles.sh/">./myles.sh</a></td>
  </tr>

  <tr>
    <td><a href="https://platform9.com/blog/container-namespaces-deep-dive-container-networking/">Container Namespaces - Deep Dive into Container Networking</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://platform9.com/">Platform 9</a></td> 
  </tr>

  <br><hr><br>

  <tr>
    <th colspan=3>
      <br>
      Linux man pages
      <br>
    </th>
  </tr>

  <tr>
    <td><a href="http://man7.org/linux/man-pages/man7/namespaces.7.html">man namespaces - Overview of Linux Namespaces</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="http://man7.org">man7.org</a></td>
  </tr>

  <tr>
    <td><a href="http://man7.org/linux/man-pages/man7/user_namespaces.7.html">man user_namespaces - overview of Linux user namespaces</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="http://man7.org">man7.org</a></td>
  </tr>

</table>  

____  
[Debian9-Docker18-CE&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-CE)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/ewsdocker.github.io/wiki)  

