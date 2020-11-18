 <p>
  <b><u>Install New Disk Drive</u></b>
</p>

<p>
 Enter the following command:
 <b>

    fdisk -l

 </b>
  to list the device assigned to the new drive.<br />

  The newest drive should not have any partitions assigned to it yet.
</p>

<p>
If the new disk drive being installed has already been initialized (has a file system on it, skip down to the section labelled <b>Check the drive label</b> to install the disk drive.<br />
<br />
If you perform the following steps, the drive contents <b>WILL BE LOST!</b>

<ul>
<p>
 The new drive will have to be initialized for use with the Linux system 
 and then be installed for use. 

 Enter the following command:
 <b>

    fdisk -l

 </b>
  to list the device assigned to the new drive.<br />

  The newest drive should not have any partitions assigned to it yet.
</p>

<p>
 Create a partition on the new disk.<br />
 <br />
  Enter the following command in the terminal:

    fdisk /dev/sdb

  In the following, the <b>highlighted</b> characters are suggested responses.
  
  <ul>

   Welcome to fdisk.<br />

   Changes will remain in memory only, until you decide to write them.<br />
   Be careful before using the write command.<br />

   Device does not contain a recognized partition table.<br />

   Created a new DOS disklabel with disk identifier 0xee12e768.<br />

   Command (m for help): <b>n</b><br />

   Partition type
   <ul>
   p   primary (0 primary, 0 extended, 4 free)<br />
   e   extended (container for logical partitions)<br />
   </ul>
   Select (default p): <b>p</b><br />

   Partition number (1-4, default 1): <b>1</b><br />
   First sector (2048-67108863, default 2048): <br />
   Last sector, +sectors or +size{K,M,G,T,P} (2048-67108863, default 67108863): <br />

   Created a new partition 1 of type 'Linux' and of size 32 GiB.<br />

   Command (m for help): <b>w</b><br />

   The partition table has been altered.<br />
   Calling ioctl() to re-read partition table.<br />

   Syncing disks.<br />

  </ul>
 </p>

 <p>

  <b><u>Create a file system on the drive</u></b><br />
  <ul>
  Enter the following command in the terminal

    mkfs.ext4 -m0 /dev/sdb1

  </ul>
 </p>
 
 <p>
  <b><u>Label the disk</u></b>.
  <ul>
  The label (in this example) will be the same as the external name of the new drive.
  Enter the following command in the terminal

    e2label /dev/sdb1 LM18XfceData

  </ul>
 </p>
 
 <p>
  <b><u>Check the drive label</u></b>.
  <ul>
   The drive label is displayed by leaving off the drive <i>volume-label</i> in the <i>e2label</i> command.

    e2label /dev/sdb1

  </ul>
 </p>

 <p>
  <b><u>Create a <i>mount-point</i> for the drive</u></b>.
  <ul>       
   Create a new folder in the <i>/media</i> folder with the same name 
   as the drive label.  Enter the following command in the terminal:

    mkdir /media/LM18XfceData

  </ul>
 </p>

 <p>
 
 <p>
  <u><b>Get a copy of the assigned <i>UUID</i> for the new drive.</b></u>
  <ul>
  Enter the following command in the terminal:

    lsblk --fs /dev/sdb1

  The <i>UUID</i> is used to identify the drive to the system.  

  Using the <i>UUID</i> in the drive tables instead of the drive 
  label makes it possible to unmount a current drive and mount 
  a different drive in it's place without having to reboot.

  </ul>
 </p>

 <p>
  <u><b>Make sure the proper <i>UUID</i> has been given</b></u>.
  <ul>
   Use the mouse to highlight, copy and paste (right button) 
   the <i>UUID</i> output from the previous command output 
   to the end of the following line on the terminal:

    blkid -U 
       
   The output should indicate the device name of the new drive (/dev/sdb1).
  </ul>
 </p>

 <p>
  <u><b>Edit <i>fstab</i></b></u>.
  <ul>
   Using an appropriate text editor in the terminal, open the <b>/etc/fstab</b> file:

    nano /etc/fstab

  <u><b>Add a description of the new drive.</b></u>
  <ul>
   Add the following to the bottom (after the last line) of the file:

    UUID=uuid /media/<label> ext4 defaults,noauto 0 0

   Replacing <b>uuid</b> with the <i>UUID</i> found in the above procedures, 
   and <b>label</b> with the disk label created with the <i>e2label</i> command.

   Save the file and exit.
  </ul>
 </p>

 <p>
  <u><b>Mount the drive</b></u>.
  <ul>
   Enter the following on the terminal:

    mount /media/<label>

   If no message is printed, the drive was (probably) mounted properly. 
  </ul>
 </p>
 
 <p>
  <u><b>Check the drive mount point</b></u>.
  <ul>
   Since this is a new drive, the only folder on it is lost+found (a.k.a. - Trash).  

    ls /media/<label>

   If it shows an empty, the drive was probably not mounted properly. 
   First, try a reboot and check the drive mount point again.
   
   If nothing has changed, use the terminal history (scroll back), 
   follow through the instruction flow above, and try to locate the problem.
  </ul>
 </p>
 
 <p>
  <u><b>Reboot the system.</b></u>
  <ul>
   Check that the drive is still mounted properly (use the ls command above).  
   If it isn't mounted, check the previous steps - usually the fstab 
   was not saved properly.
  </ul>
 </p>
</ul>
