### Preliminary remarks
In a normal setup, the system consist of three servers:
* Main Server
* Play-Out-Server
* Stream and Record Server

Note: 

For exchange media with other studios, producers or radio stations, we use dropbox. But the install of a headless dropbox is not part of this instructions. See [Dropbox headless installation](https://www.dropbox.com/de/install-linux)

## Requirement
Up to date ubuntu server (currently 16.04) installation with: 
* LAMP
* OpenSSH
* Samba

### IP config
Set static IP:

    sudo nano /etc/network/interfaces    

For example:

    iface eth0 inet static
    address 192.168.2.44
    netmask 255.255.255.0
    gateway 192.168.2.1
    dns-nameservers 192.168.2.1    

then: 

    sudo /etc/init.d/networking restart
or

    sudo reboot    

### Load installscript
    wget https://raw.githubusercontent.com/srb-fm/admin-srb/master/install/00_install_admin_srb_files.sh    
Make it executable:

    sudo chmod u+x 00_install_admin_srb_files.sh    
Run it:

    ./00_install_admin_srb_files.sh    
After that, delete the file:

    rm 00_install_admin_srb_files.sh    

### Install packages
Make it executable:

    sudo chmod u+x admin-srb/install/*.sh    
and run:

    admin-srb/install/./01_install_srb_server_packages_from_ubuntu_16.sh
    admin-srb/install/./02_install_srb_server_firebird_from_ubuntu_16.sh    

### Firebird sql-server config
You can create a empty database or restore a backup from an existing admin-srb. If you plan to restore a database, copy the database backupfile in 

    ~/srb-backup-firebird
and take the filename without the extension for the following step.

To config the firebird sql server,
run:

    admin-srb/install/./03_config_firebird.sh    

### Data storage
If you storage media data on separate harddisks, now mount this disks. 
It's recommended to make an array with two disks to have a mirror of your data.

Make the mountpoint:

    sudo mkdir /mnt/data_server    

Edit the fstab to mount your disk or raid:

    sudo nano /etc/fstab    

Mount with:

    sudo mount -a    


### Config media paths
To make data paths and set permissions,
run:

    admin-srb/install/./04_config_paths.sh    

### Data access via samba
To access Data you have to configure samba now.
* Users (System an Samba)
* Directories 
* Credentials

**Users**

First, you have to add the necessary users to the system!

You can check the system users with:

    cut -d: -f1 /etc/passwd

Add the users of the another admin-srb servers and maintanance users to the system:

    sudo adduser myusername --no-create-home

Add the user to the group users:

    sudo usermod -aG users myusername

Add the user as samba user and be sure to type in the correct passwords:

    sudo smbpasswd -a myusername

You can check existing samba users with:

    sudo pdbedit -L

**Samba config**

Edit the config file:

    sudo nano /etc/samba/smb.conf    

Edit the workgroup name, for example

       workgroup = SRB-Net

Set security to "user", add in the Authentication section:

    security = user

Deactivate guest access (comment out with ;):

    ;   usershare allow guests = yes

Add the share definitions:

    [Play_Out_Server_x]
        comment = Play-Out-Server x
        path = /mnt/data_server/Play_Out_Server
        valid users = admin-srb                                                                     
        force user = admin-srb   
        read only = No
        force create mode = 0660
        force directory mode = 0660

    [Play_Out_Archiv_x]
        comment = Play-Out-Archiv x
        path = /mnt/data_server/Play_Out_Archiv
        valid users = admin-srb                                                                  
        force user = admin-srb   
        read only = No
        force create mode = 0660
        force directory mode = 0660    

You can test your samba config with:

    testparm -v

To activate it, type:

    sudo service smbd stop 
    sudo service smbd start

**It's important to make the path:**

    /mnt/data_server/Play_Out_Server    
for admin-srb via samba share over the fstab additionally available in:

    ~/srb-net/play_out_server    

To do this, edit:

    sudo nano /etc/fstab
and add:

    //192.168.66.77/Play_Out_Server_x /home/admin-srb/srb-net/play_out_server cifs credentials=/home/admin-srb/.smbcredentials,uid=1000,gid=1000,file_mode=0644,dir_mode=0755,nobrl 0 0

Don't forget the .smbcredentials file for authentication for this directory and edit IP, share name and home directory in the fstab mount string!

To activate the mounted Play_Out_Server_x, type:

    sudo mount -a

### Apache config
To config apache for admin-srb,
run:

    admin-srb/install/./05_config_apache_from_ubuntu_16.sh

Set the DocumentRoot to:

    /var/www/srb-intra/public_html   
Therefor, edit this files:

    sudo nano /etc/apache2/sites-available/000-default.conf
    sudo nano /etc/apache2/sites-available/default-ssl.conf

Put this directive in the virtualhost section of this two files:

    <IfModule dir_module>
                DirectoryIndex index.shtml
        </IfModule>
        <IfModule mime_module>
                # To parse .shtml files for server-side includes (SSI):
                # (You will also need to add "Includes" to the "Options" directive.)
                #
                AddType text/html .shtml
                AddOutputFilter INCLUDES .shtml
       </IfModule>

       <Directory /var/www/srb-intra/public_html/>
                Options Indexes FollowSymLinks MultiViews Includes
                AllowOverride All
                Require all granted
        </Directory>

        Alias /media_play_out/ "/mnt/data_server/Play_Out_Server/"
        <Directory "/mnt/data_server/Play_Out_Server/">
                Options Indexes FollowSymLinks MultiViews Includes
                AllowOverride All
                Require all granted
        </Directory>

        Alias /media_play_out_archiv/ "/mnt/data_server/Play_Out_Archiv/"
        <Directory "/mnt/data_server/Play_Out_Archiv/">
                Options Indexes FollowSymLinks MultiViews Includes
                AllowOverride All
                Require all granted
        </Directory>

Create or order a SSL certifikate to make intranet access secure. Config it in:

    /etc/apache2/sites-available/default-ssl.conf    

Enable the changes:

    sudo a2ensite 000-default.conf
    sudo a2ensite default-ssl.conf
    sudo service apache2 restart

### Config crontabs
To run the tools, it's necessary to execute the most scripts on a fix time. You have the 
* user crontab and the 
* root crontab. 

The most tools are running from the user crontab. To edit type:

    crontab -e
and put in the entrys from [/stuff/crontab_entrys.template](https://github.com/srb-fm/admin-srb/blob/develop/stuff/crontab_entrys.template) 

To run tasks with root permissions, edit:

    sudo nano /etc/crontab
and put in the entrys from [stuff/crontab_sys_entrys.template](https://github.com/srb-fm/admin-srb/blob/develop/stuff/crontab_sys_entrys.template)

In booth crontabs edit the home path to the scripts!
All entries are deactivated with a trailing #. To activate it, remove each # step bey step with checking the correspondent tool.

**Important!**

**Make sure not activate the wrong tasks for syncing data and media!!! A wrong setting can result in lost of data and media!**

### Coffee
Now you can take a cup of coffee...and wipe away your sweat...