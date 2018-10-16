### ewsdocker/debian-openjre version notes.

**debian-openjre:9.5.7 - all branches**  

- eliminated desktop start scripts  

    + requires manual startup  


- incorporates changes to the following ewsdocker container stack elements:  

  **debian-base-gui**  - all branches  
  **debian-base** - version 9.5.4  
  **debian** - version 9.5  


**debian-openjre:9.5.7-gtk3**  

- removed redundant inclusion of libgtk3 libraries, already provided by debian-base-gui:9.5.4-gtk3  

