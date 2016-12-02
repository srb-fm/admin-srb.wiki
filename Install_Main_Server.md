## Requirement
up to date ubuntu server installation with 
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

### Firebird config
Run:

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

### Data access via samba
To access Data you have to configure samba now.
* Users (System an Samba)
* Directories 
* Credentials

### Config media paths
To make data paths and set permissions,
run:
    admin-srb/install/./04_config_paths.sh    



    