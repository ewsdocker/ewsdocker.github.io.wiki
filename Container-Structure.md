<u><h2>Debian Container Structure</h2></u>

All of the <b>ewsdocker/debian</b> images create containers with a pre-defined structure, which lends itself to replication within each created containers, even those used as a base for creating new container.  To accomplish this, the <b>Dockerfile</b> copies the contents of an image folder named <i>scripts</i> to the new container's <i><b>/</b></i> (or "root") folder.  


   [[/images/scripts-1.png|structure]]  

In the standard container, these folders are copied <b><i>after</i></b> installing all of the container packages, and will <b><i>overlay</i></b> the contents of duplicate files with those in the copied folders.  

    COPY scripts/. /  

If this statement is moved so that the copying of the folders happens  <b><i>before</i></b> installing the container packages, the package contents will <b><i>overlay</i></b> the contents of duplicate files with those in the package.   
