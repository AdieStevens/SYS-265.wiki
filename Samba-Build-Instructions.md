# Installing Samba 
* Sudo apt update
* Sudo apt install samba 
* whereis samba (See the location) 
# Creating Shared Folder
* mkdir /home/user/sambashare/ (or wherever you want it) 
# Configurations
* vi or nano into "/etc/samba/smb.conf" 
* Go to bottom of this file and type the following

* [sambashare]
    * comment = Samba share directory
    * path = /your/path
    * read only = no 
    * writeable = yes
    * browseable = yes
    * guest ok = no
    * valid users = @new_user
* Sudo service smbd restart
* Sudo ufw allow samba
* To create a new user do command "smbpasswd -a <username>" you will use this to sign into the shared folder later 

# Connecting to share
