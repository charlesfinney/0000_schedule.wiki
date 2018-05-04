# checklist for security hardening.

## BIOS
### Coreboot
* https://www.coreboot.org/Build_HOWTO
* Libreboot Hardware Support and Set Up
* https://libreboot.org/docs/install
### Pre Compiled Libreboot ROMS
* https://mirror.math.princeton.edu/pub/libreboot/
## VPN
### VPN Reviews
https://www.pcmag.com/article2/0,2817,2403388,00.asp
https://www.cnet.com/best-vpn-services-directory/
https://www.pcworld.com/article/3198369/privacy/best-vpn-services-apps-reviews-buying-advice.html
### OpenVPN Set Up
https://openvpn.net/index.php/open-source/documentation/howto.html
https://torguard.net/knowledgebase.php?action=displayarticle&id=53
### WebRTC Detection
https://ipleak.net/
## Filesystem Encryption
https://www.cyberciti.biz/hardware/howto-linux-hard-disk-encryption-with-luks-cryptsetup-command/
## RAM Disk---------------------------------------------------------------------------------------------------
https://www.techrepublic.com/article/how-to-use-a-ramdisk-on-linux/
https://www.howtoforge.com/storing-files-directories-in-memory-with-tmpfs
## Malware Detection------------------------------------------------------------------------------------------
https://www.howtoforge.com/tutorial/configure-clamav-to-scan-and-notify-virus-and-malware/
https://www.howtoforge.com/tutorial/how-to-scan-linux-for-malware-and-rootkits/
## Firewall---------------------------------------------------------------------------------------------------
### IP Tables
https://www.howtogeek.com/177621/the-beginners-guide-to-iptables-the-linux-firewall/
https://www.booleanworld.com/depth-guide-iptables-linux-firewall/
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-basic-iptables-firewall-on-centos-6
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-iptables-on-ubuntu-14-04
### UFW
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-14-04
## Security Modules-------------------------------------------------------------------------------------------
### AppArmor
https://help.ubuntu.com/lts/serverguide/apparmor.html
https://wiki.archlinux.org/index.php/AppArmor
https://debian-handbook.info/browse/stable/sect.apparmor.html
### SELinux
https://wiki.centos.org/HowTos/SELinux
https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-1-basic-concepts
https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-2-files-and-processes
https://www.digitalocean.com/community/tutorials/an-introduction-to-selinux-on-centos-7-part-3-users
## Miscellaneous---------------------------------------------------------------------------------------------
### Disable USB Storage
https://www.cyberciti.biz/faq/linux-disable-modprobe-loading-of-usb-storage-driver/  
sudo echo -e "blacklist uas\nblacklist usb_storage" > /etc/modprobe.d/blacklist_usbdrive.conf  
### Spectre / Meltdown Check
https://github.com/speed47/spectre-meltdown-checker  
https://www.cyberciti.biz/faq/patch-spectre-vulnerability-cve-2017-5753-cve-2017-5715-linux/  
### Generate Random Passwords
https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/
### Secure Delete and Test Recovery
https://github.com/gordonrs/thc-secure-delete  
https://github.com/cgsecurity/testdisk  
### Anonymity Network
https://www.torproject.org/
### Email Encryption 
https://www.openpgp.org/software/
### Security-Enhanced Linux Distribution for Servers
http://openwall.com/Owl/
### Live OS
https://tails.boum.org/
### CentOS 
https://www.centos.org/
https://www.centos.org/docs/5/html/Deployment_Guide-en-US/rhlcommon-chapter-0001.html