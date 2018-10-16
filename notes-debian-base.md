### ewsdocker/debian-base version notes.


**9.5.4**  

- eliminated desktop start scripts  

    + requires manual startup  


- **docker-deb-start - version 0.0.4 desktop container runner**  

    + completely re-designed to fix many irritations;  
    + supports _latest_, or _un-tagged_, version;  
    + desktop support for _re-tagged_ versions;  


- **lms-setup - container installer**  

    + Upgrade to **lib/lmssetupContainer-0.0.3.sh**  


- **lib/lmssetupContainer-0.0.3.sh**  

    + Added environment variables from _Dockerfile_ to fix container naming problems  
      LMSBUILD\_NAME  
      LMSBUILD\_VERSION  


