<h2>ewsdocker Containers and Docker User Namespaces</h2>

<h3>Docker User Namespaces - An Overview</h3>  
<ul>  

Newer Linux releases (post 3.8) ship with <b>LXC</b>, a userspace interface for the Linux kernel containment features, including <i>kernel namespaces</i> (<i>ipc</i>, <i>uts</i>, <i>mount</i>, <i>pid</i>, <i>network</i> and <i>user</i>).  Using a built-in <b>API</b> and simple tools, <i>LXC</i> allows users to easily create and manage system and/or application containers.

The creator of a new <i>user namespace</i> is given a complete set of enabled capabilities within the <i>namespace</i>, regardless of the user ID or capabilities on the host system. Having a <b>uid</b> of <i>0</i> and a <b>gid</b> of <i>0</i> in the local user namespace no longer adds any special privileges <i>outside</i> of the namespace. 

<b>Docker</b> utilizes the <i>LXC API</i> to provide <i>user namespaces</i> through the <i>userns-remap</i> mechanism, introduced as a new containment namespace in <i>Docker Engine 1.10</i>.  The remapped engine operates in its own environment, with its own container directory.  

</ul> 

<h3>ewsdocker Containers</h3>  
<ul>  
All <b>ewsdocker/debian</b> containers, unless otherwise indicated, are intended to be created on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s.  This means that the container has been designed to run internally as <b>root</b> and externally (in the <b>Docker</b> <i>host</i>) as the calling user.  

To use an <b>ewsdocker/debian</b> container on a system without <b>Docker</b> <i>user namespace</i>s, or to use a Docker container not designed to be used with <i>user namespace</i>s on a system configured to use <b>Docker</b> <i>user namespace</i>s, add the following flag to the **docker create**, **docker run** and/or **docker exec** commands:  
<ul>  

    --userns=host  


</ul>  
</ul>  

<h3>Additional information</h3>
<ul>  
For further information about the <b>Docker</b> implementation of <i>user namespace</i>s, refer to <a href="https://success.docker.com/article/introduction-to-user-namespaces-in-docker-engine"><b>Introduction to User Namespaces in Docker Engine</b></a>, from <a href="https://success.docker.com/">Docker Success Center</a>, or additional resources on the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNs-Resources">UserNs-Resources</a> wiki page.  

To implement <b>Docker</b> <i>user namespace</i>s in Debian 9, refer to the <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/Debian9-Docker18-UserNs">Enable Docker v.18 User-Namespaces on Debian 9.4</a> wiki page.

</ul>  




