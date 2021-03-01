<h2><u>Debian 10 + Intel oneAPIBase Toolkit</u></h2>  

<ul>
 <b><u>Preliminary Documentation</u></b> - December 19, 2020.
</ul>

<hr />

<dl>
 <dt><a href="#intel-one">Intel oneAPIBase Toolkit</a></dt>
 <dd>
  <br />
  The Intel oneAPIBase Toolkit for Cross Architecture Development.
  <dl>
   <dt><a href="#i1InstRepo">Install the Repository</a></dt>
   <dd>
   <br />
   <li><a href="#i1rem">Remove any installed oneAPIBase Toolkit Artifacts</a></li>
   <li><a href="#i1key">Install the public key</a></li>
   <li><a href="#i1repo">Add the repository</a></li>
   <li><a href="#i1base">Install the Base Toolkit</a></li>
    
   </dd>
  </dl>

  <dl>
   <dt><a href="#i1inst-ide">Install the Eclipse IDE</a></dt>
   <dd>
   <br />
<!--  
   <li><a href="#i1rem">Remove any installed oneAPIBase Toolkit Artifacts</a></li>
-->  
   </dd>
  </dl>

  <dl>
   <dt><a href="#i1pkg">Listing Repository Contents</a></dt>
   <dd>
   <br />
   <li><a href="#i1all">All Packages</a></li>
   <li><a href="#i1pkg">Toolkit Packages</a></li>
   <li><a href="#i1alone">Standalone Components</a></li>
   <li><a href="#i1alonerun">Runtime Library Packages</a></li>
    
   </dd>
  </dl>

 </dd>

  <dl>
   <dt><a href="#resources">Resources</a></dt>
   <dd>
   <br />
   <li><a href="#resOneApiBase">Intel oneAPIBase Toolkit</a></li>
   </dd>
  </dl>

</dl>

<hr />

<a name="i1InstRepo"></a><b><u>Install the Repository</u></b><br />  
<br />  

 <ul>

 <a name="i1rem"></a><b><u>Remove any installed oneAPIBase Toolkit Artifacts</u></b>  
  <ul>

    apt autoremove intel-hpckit intel-basekit  

   </ul>

 <a name="i1key"></a><b><u>Install the public key</u></b>  
  <ul>

    wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB  
    apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
    rm GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB

   </ul>

 <a name="i1repo"></a><b><u>Add the repository</u></b>  
  <ul>

    add-apt-repository "deb https://apt.repos.intel.com/oneapi all main"  
    apt-get update

  </ul>

 <a name="i1base"></a><b><u>Install the Base Toolkit</u></b>  
  <ul>

    apt install -y intel-basekit

  </ul>
 </ul>
 
 <hr />

 <a name="i1inst-ide"></a><b><u>Install Eclipse IDE</u></b><br />
  <ul>

 <a name="i1all"></a><b><u>Install the IDE</u></b>  
  <ul>

  <br />

  </ul>


 </ul>

 <hr />

 <a name="i1pkg"></a><b><u>Listing Repository Contents</u></b><br />
  <ul>

 <a name="i1all"></a><b><u>All Packages</u></b>  
  <ul>

    apt-cache pkgnames intel  

  or  

    apt-cache pkgnames intel | grep kit$  


  </ul>

 <a name="i1pkg"></a><b><u>Toolkit Packages</u></b>  
  <ul>

    apt-cache pkgnames intel | grep kit | grep -v runtime

  </ul>

 <a name="i1alone"></a><b><u>Standalone Components</u></b>  
  <ul>

    apt-cache pkgnames intel | grep intel-oneapi | grep -v intel-oneapi-runtime

  </ul>

 <a name="i1alonerun"></a><b><u>Runtime Library Packages</u></b>  
  <ul>

    apt-cache pkgnames intel | grep intel-oneapi-runtime

  </ul>

  </ul>
 
<hr />
<hr />

<a name="resources"></a><b><u>Resources</u></b>
<ul>

 <table border=0>  
 <tr>  
  <th colspan=3>  
   <p>
   <a name="resOneApiBase"></a><b><u>Intel oneAPIBase Toolkit</u></b>
   </p>
  </th>  
 </tr>  

 <tr>  
  <td colspan=3>  
   &nbsp;
  </td>  
 </tr>  

  <tr>
    <td><a name="onehome" 
           href="https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit.html">Intel® oneAPI Base Toolkit</a>
    </td>  
    <td align=right>&nbsp;at&nbsp;&nbsp;</td>  
    <td><a href="https://software.intel.com">Your Official Source for Developing on Intel® Hardware and Software</a></td>  
  </tr>  

 <tr>  
  <td colspan=3>  
   &nbsp;
  </td>  
 </tr>  

</table>  

</ul>

</body>
