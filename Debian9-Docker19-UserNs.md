<table border=0>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td align="center">
      <ul>
        This page is currently being tested and should be considered as being<br>
         <br><b>UNDER CONSTRUCTION</b>.
      </ul> 
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>  

### Enable Docker v.19 User-Namespaces on Debian 9.11  

<table border=0>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>
      <ul>This document applies to <b>Docker version 19.01</b>, and newer, on <b>Debian 9</b>.
<br>
<br>
For <b>Docker Version 18</b>, goto the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs">Enable Docker v.18 User-Namespaces on Debian 9</a> Wiki page.
<br>
<br>
For <b>Docker Version 17</b>, goto the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker17-UserNs">Enable Docker v.17 User-Namespaces on Debian 9</a> Wiki page.
      </ul> 
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>  

For a detailed discussion of how **Linux and Docker User-Namespaces** works, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">Linux LXC and Docker User Namespaces Resources</a> wiki page.  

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

    echo 'kernel.unprivileged_userns_clone=1' > /etc/sysctl.d/00-local-userns.conf
    service procps restart  

**3. Create docker remap user**:

Edit the file /etc/docker/daemon.json** and add the following:  

    {  
        “userns-remap”: “default”  
    }  

Note: Use a comma (,) to separate entries in daemon.json.

**4. Reboot and sign in as root (sudo -s).**

This step will create the default user, **dockremap**.  

However, in **Debian 9** and **docker-ce 18.06** or older, the following step is still required.

**5. Edit the file /etc/docker/daemon.json**

Modify the userns-remap entry:  

    {  
        “userns-remap”: “user-name”  
    }  

where "user-name" is a user (e.g. - _you_) in the _/etc/passwd_ file.

**6. Configure subordinate user identifiers**  

Edit the file **/etc/subuid** and add user id's to be mapped, as shown below, if they don't already exist.  

The format of the **/etc/subuid** file is  

    user-name:user-id:count  

For example,  

    jay:1000:1  
    jay:100000:65536  

The first line maps the **root** user in the _docker container_ to user id **1000** in the _docker host_ (refer to <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a> for an explanation).

**7. Configure subordinate group identifiers**  

Edit the file **/etc/subgid** and add user group id's to be mapped, as shown below, if they don't already exist.  

The format of the **/etc/subgid** file is  

    user-name:group-id:count  

For example,  

    jay:1001:65536  
    jay:100000:65536  

where <i>1001</i> is the <i>group-id of the <b>docker</b> group</i>, instead of the <b>user-group</b> id (refer to <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">Use Linux user namespaces to fix permissions in docker volumes</a> for an explanation).

**8. Reboot**  

<hr>  

#### Test user-remapping


**1. Download and start a simple command-shell container**

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

**2. At the # prompt, create a file** 

    touch /testdir/testfile  

**4. Check ownership of the file**  

    ls -l /testdir/testfile  
    ls -ln /testdir/testfile  

The first output should show ownership by **root:root**, and the second output should show ownership by **0:0**.  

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


____  

For additional information about <b>Docker</b> <i>user namespace</i>s or Linux LXC <i>user namespace</i>s, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">Linux LXC and Docker User Namespaces Resources</a> wiki page.  

____  
[Debian9-Docker18-CE&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-CE)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/ewsdocker.github.io/wiki)  

