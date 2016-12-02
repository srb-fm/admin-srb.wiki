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

