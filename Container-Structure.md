<u><h2>Debian Container Structure</h2></u>

All of the <b>ewsdocker/debian</b> images create containers with a pre-defined structure, which lends itself to replication within each created container, including those used as a base for a new container.  

<u><h4>Copying The Structure</h4></u>  

<ul>

To accomplish this, the <b>Dockerfile</b> copies the contents of an image folder named <i>scripts</i> to the new container's <i><b>/</b></i> (or "root") folder.  


   [[/images/scripts-1.png|structure]]  

In the standard container, these folders are copied <b><i>after</i></b> installing all of the container packages, and will <b><i>overlay</i></b> the contents of duplicate files with those in the copied folders.  

    COPY scripts/. /
</ul>  
<ul>  
If this statement is moved to a position in the <b>Dockerfile <i>before</i></b>, the installion of the container packages will <b><i>overlay</i></b> any duplicate files.  

The structure is created by <b>ewsdocker/debian-base</b>.  The <b><i>etc</i></b> and <b><i>var</i></b> folders contain system supervisor and initialization files, and are discussed in more detail in the [ewsdocker/debian-base](https://github.com/ewsdocker/debian-base/wiki) documentation.  

</ul>  

