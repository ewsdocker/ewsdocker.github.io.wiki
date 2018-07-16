<u><h3>Docker User Namespace Overview</h3></u>

The newer Linux releases (post 3.8) ship with <b>LXC</b>, a userspace interface for the Linux kernel containment features, including <i>kernel namespaces</i> (<i>ipc</i>, <i>uts</i>, <i>mount</i>, <i>pid</i>, <i>network</i> and <i>user</i>).  Using a built-in <b>API</b> and simple tools, <i>LXC</i> allows users to easily create and manage system and/or application containers.

The creator of a new <i>user namespace</i> is given a complete set of enabled capabilities within the <i>namespace</i>, regardless of the user ID or capabilities on the host system. Having a <b>uid</b> of <i>0</i> and a <b>gid</b> of <i>0</i> in the local user namespace no longer adds any special privileges <i>outside</i> of the namespace. 

<b>Docker</b> utilizes the <i>LXC API</i> to provide <i>user namespaces</i> through the <i>userns-remap</i> mechanism, introduced as a new containment namespace in <i>Docker Engine 1.10</i>.  The remapped engine operates in its own environment, with its own container directory.  

