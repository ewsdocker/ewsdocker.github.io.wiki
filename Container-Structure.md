<u><h2>Debian Container Structure</h2></u>

All <b>ewsdocker/debian</b> images create containers with a pre-defined structure, which lends itself to replication within each created container, including those used as a base for a new container.  

   [[/images/scripts-1.png|structure]]  

<ol>  
<li><u><h4>Copying The Structure</h4></u>  

With all <b>ewsdocker/debian</b>-based containers, the <i><b>scripts</b></i> folder is installed in the container's file system root folder (/) <b>after</b> the installation of container packages.  

In the standard container, these folders are copied <b><i>after</i></b> installing all of the container packages, and will <b><i>overlay</i></b> the contents of duplicate files with those in the copied folders.  

    COPY scripts/. /  

If this statement is moved to a position in the <b>Dockerfile <i>before</i></b>, the installion of the container, the installed packages will <b><i>overlay</i></b> any duplicate files in the copied structure.  

The <b><i>etc</i></b> and <b><i>var</i></b> folders contain system supervisor and initialization files, and are discussed in more detail in the [ewsdocker/debian-base](https://github.com/ewsdocker/debian-base/wiki) documentation.  

</li>

<li><u><h4>The <i>usr</i> folder contents</h4></u>  

The <b>usr</b> folder is used to <i>personalize</i> the container.  The following image illustrates the basic configuration to use the <b>Debian-Container-Runner</b>, taken from the <b>ewsdocker/debian-eclipse-php</b> docker container:


   [[/images/scripts-usr-local.png|structure]]  


</li>  
</ol>  

