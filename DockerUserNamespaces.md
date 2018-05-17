**Enable Docker UserNamespaces**  

____

<table border=1>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>After following this procedure, previously downloaded images and/or created containers will <b>NO LONGER</b> be available with docker images or docker ps -a.</b>  They may be restored by changing the name of <b>/etc/docker/daemon.json</b> and then rebooting, at the cost of subordinate namespaces no longer being available.
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>

For a detailed discussion of how **Linux and Docker User-Namespaces** works, refer to the _Resources_ list at the end of this document.  

______  

**Enable Docker User-Namespaces** - Perform the following steps:

**1. Login as root**  

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  

**2. Edit the file /etc/docker/daemon.json**

Add the following:  

    {  
        “userns-remap”: “user-name”  
    }  

where "user-name" is a user in the _/etc/passwd_ file.

Note: Use comma (,) to separate entries in daemon.json.

**3. Configure subordinate user identifiers**  

Edit the file **/etc/subuid** and add user id's to be mapped, as shown below.  

The format of the **/etc/subuid** file is  

    user-name:user-id:count  

For example,  

    jay:1000:1  
    jay:100000:65536  

**4. Configure subordinate group identifiers**  

Edit the file **/etc/subgid** and add user group id's to be mapped, as shown below.  

The format of the **/etc/subgid** file is  

    user-name:group-id:count  

For example,  

    jay:1002:65536  
    jay:100000:65536  

where _1002_ is the _group-id of the **docker** group_, instead of the **user-group** id.  

**5. Reboot to install the changes.**  

______

**Test user-remapping**


**1. Login as root**  

Or **su**, or **sudo -s**, or use **sudo** before restricted commands.  

**2. Download and start a simple command-shell container**

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

**3. At the # prompt, create a file** 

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

For the examples above, the output should show owned by **jay:docker** and **1000:1002**.  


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
    <td><a href="https://docs.docker.com/engine/security/userns-remap/">Isolate containers with an user namespace</a></td>
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>
    <td><a href="https://docs.docker.com">Docker Docs</a></td>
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

