
The Installation Method screen allows user to choose whether to perform a new installation or an upgrade. 
    
If user choose upgrade, the Partition Information and Package Selection options are disabled and allows 
to configure- Basic configuration, Boot Loader Options, Network Configuration, Pre and Post installation 
script. New installation allow all configuration which disabled in upgrade.  
 
Both new installation and upgrade allows installation source to choose type of installation and upgrade from following options:
+ __DVD__ - Choose this option to install or upgrade from the Red Hat Enterprise Linux DVD.
* __NFS__ - Choose this option to install or upgrade from an NFS shared directory. It has two field NFS server and NFS directory, NFS server contain a fully-qualified domain name or IP address. NFS directory contain the name of the NFS directory that contains the variant directory of the installation tree. 
****************For example,****************
 If the NFS server contains the directory /mirrors/redhat/i386/Server/, enter /mirrors/redhat/i386/ for the NFS directory.
* __FTP__ - Choose this option to install or upgrade from an FTP server. The FTP server field contain fully-qualified domain name or IP address. For the FTP directory, enter the name of the FTP directory that contains the variant directory. 
****************For example,****************
If the FTP server contains the directory /mirrors/redhat/i386/Server/, enter /mirrors/redhat/i386/Server/ for the FTP directory. If the FTP server requires a username and password, specify them as well.
* __HTTP__ - Choose this option to install or upgrade from an HTTP server. HTTP server field contain the fully-qualified domain name or IP address. HTTP directory contain the name of the HTTP directory that contains the variant directory. 
****************For example,**************** 
If the HTTP server contains the directory /mirrors/redhat/i386/Server/, enter /mirrors/redhat/i386/Server/ for the HTTP directory.
* __Hard Drive__ - Choose this option to install or upgrade from a hard drive. Hard drive installations require the use of ISO images. Enter the hard drive partition that contains the ISO images (for example, /dev/hda1) in the Hard Drive Partition text box. Enter the directory that contains the ISO images in the Hard Drive Directory text box.

![Image of Installation Configuration](https://github.com/Kickstart-Server-Configuration-Tool/Fedora-Kickstart-Project/blob/master/Component%20Images/2.Installation%20Configuration.png?raw=true "Installation Configuration")

[Next Page .....](https://github.com/Kickstart-Server-Configuration-Tool/Fedora-Kickstart-Project/wiki/Boot-Loader-Configuration)