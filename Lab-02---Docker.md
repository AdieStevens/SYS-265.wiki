# Key Notes 
* First we needed to give our ubuntu box a static IP which is different than before when we could just use nmtui 
 - We had to go into our text editor nano and go to our file "/etc/netplan/00-install-config.yaml"
once in there under "address" type "- ip address/24" 
 - then "sudo netplan apply" 
 - you also want to apply dhcp so you would want to type over from dhcp4: "true" 
- then again "sudo netplan apply"  
- to change host name it would just be "sudo hostname 'new-hostname'" you might have to reboot to see new hostname 
- then same as usual add it to your records on AD. 
- 


