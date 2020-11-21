<b><u>Enable Docker v.19 User-Namespaces on Debian 10.6.0</u></b>.
 - November 20, 2020.
<hr />

For a detailed discussion of how <i>Linux and Docker User-Namespaces</i> works, 
refer to the 
<a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">
   Linux LXC and Docker User Namespaces Resources</a> 
wiki page.  

<hr />  

<table border=0>
  <tr>
    <th colspan="3">NOTICE</th>
  </tr>  
  <tr>
   <td>&nbsp;&nbsp;</td>
   <td>
   <p>
   After following this procedure, previously downloaded <i>docker images</i> 
   and/or created containers wil <b>NO LONGER</b> be available with 
   <i>docker images</i> or <i>docker ps -a</i>.
   </p>
   <p>
   They may be restored by changing the name of 
   <b>/etc/docker/daemon.json</b> and then rebooting, 
   at the cost of subordinate namespaces no longer being available.
   </p>
   </td>
   <td>&nbsp;&nbsp;</td>
  </tr>
</table>

<hr />

<b><u>Enable Docker User-Namespaces</u></b>
<ul>

 <u><b>Login as root</b></u>
 <ul>  
  
  Or <b>su</b>, or <b>sudo -s</b>, or use <b>sudo</b> before restricted commands.  

 </ul>

<b><u>Enable user-namespaces</b></u>
 <ul>  

 <p>
 <b>Debian 10</b> ships with <i>user-namespaces</i> included in the kernel, 
 but it is not enabled by default on older distributions.  
 The following line will show the current status:

    sysctl kernel.unprivileged_userns_clone  

  If the value is 0 (zero), execute the following 2 lines to enable 
  the <i>unprivileged user-namespaces</i> and reload <i>/proc</i>:  

    sysctl -w kernel.unprivileged_userns_clone=1
    service procps restart  

  </p>
 </ul>

<b><u>Create docker remap user</b></u>
 <ul>  

 <p>
  Edit the file <b>/etc/docker/daemon.json</b> and add the following:  

    {  
            “userns-remap”: “default”  
    }  

   Note: Use a comma (,) to separate entries in daemon.json.
  </p>
 </ul>

<b><u>Reboot and sign in as root (sudo -s)</b></u>.
 <ul>  

 <p>
 This step will create the default user, <b>dockremap</b>.  
 </p>
 </ul>

<b><u>Edit the file /etc/docker/daemon.json</b></u>
 <ul>  

 <p>
  Modify the <i>userns-remap</i> entry:  

    {
            "userns-remap": "jay",
            "max-concurrent-downloads": 1,
            "max-concurrent-uploads": 1
    }

  where "user-name" is a user (e.g. - <i>you</i>) in the <i>/etc/passwd</i> file.
 </p>
 </ul>
 
 <b><u>Configure subordinate user identifiers</b></u>
 <ul>  

 <p>

  Edit the file <b>/etc/subuid</b> and add user id's to be mapped, 
  as shown below, if they don't already exist.  
 </p>
 <p>
 The format of the <b>/etc/subuid</b> file is  

    user-name:user-id:count  

 </p>
 <p>
  For example,  

    jay:1000:1  
    jay:100000:65536
    dockremap:165536:65536
  </p>
  
  <p>
   The first line maps the <b>root</b> user in the <i>docker container</i> 
   to user id <b>1000</b> in the <i>docker host</i> (refer to 
   <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">
      Use Linux user namespaces to fix permissions in docker volumes</a> 
   for an explanation).
  </p>
  </ul>

  <p>
   <b><u>Configure subordinate group identifiers</u></b>
   <ul>
   
   <p>
   Edit the file <b>/etc/subgid</b> and add user group id's to be mapped, as shown below, if they don't already exist.  
   </p>

   <p>
   The format of the <b>/etc/subgid</b> file is  

    user-name:group-id:count  
   </p>
   <p>
   For example,  

    jay:1001:65536  
    jay:100000:65536  

   where <i>1001</i> is the <i>group-id of the <b>docker</b> group</i>, 
   instead of the <b>user-group</b> id (refer to 
   <a href="https://www.jujens.eu/posts/en/2017/Jul/02/docker-userns-remap/">
      Use Linux user namespaces to fix permissions in docker volumes</a> 
   for an explanation).
  </p>
  </ul>

 <b><u>Reboot</b></u>

 </ul>
</ul>

<hr />

<b><u>Test user-remapping</u></b>
<ul>

 <b><u>Download and start a simple command-shell container</u></b>
 <ul>

    docker run -it --name=shell --rm -v /tmp:/testdir alpine:latest /bin/sh  

  </ul>

 <b><u>At the # prompt, create a file</u></b>
 <ul>

    touch /testdir/testfile  

 </ul>

<b><u>Check ownership of the file</u></b>
 <ul>

    ls -l /testdir/testfile  
    ls -ln /testdir/testfile  

  The first output should show ownership by <b>root:root</b>, 
  and the second output should show ownership by <b>0:0</b>.  

 </ul>

<b><u>Exit the docker container (exit)</u></b>
 <ul>

  <p>
  Check the file ownership of the newly created <b>/tmp/testfile</b>

    ls -l /tmp/testfile  
    ls -ln /tmp/testfile  

  the first output should show ownership by <b>user-name:docker-group</b>, 
  and the second output should show ownership by <b>user-id:docker-group-id</b>.
  <br>
   For the examples above, the output should show owned by <b>jay:docker</b>
   and <b>1000:1001</b>.
  </p>

</ul>

<hr />

<b><u>Disable user-namespace remapping for a container</u></b>
<ul>

 <p>
 To disable the Docker user namespace remapping on a container basis, 
 add the following flag to the <i>docker create</i>, <i>docker run</i> 
 and/or <i>docker exec</i> commands:

    --userns=host  

 </p>
 </ul>

<hr />

For additional information about <b>Docker</b> <i>user namespace</i>s or 
Linux LXC <i>user namespace</i>s, refer to the 
<a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">
   Linux LXC and Docker User Namespaces Resources</a> 
wiki page.  

