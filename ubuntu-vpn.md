# OpenVPN
```
sudo apt install network-manager-openvpn
```

# strongswann
strongSwan is an OpenSource IPsec-based VPN solution.

Install Network Manager strongSwan Plugin
```
sudo apt install network-manager-strongswan
```  

These packages are also needed to connect successfully
```
sudo apt-get install libstrongswan-extra-plugins $ sudo apt-get install libcharon-extra-plugins $ sudo apt-get install strongswan
```  

add the following to `/etc/strongswan.conf`
```
charon-nm { load_modular = yes send_vendor_id = yes plugins { include strongswan.d/charon/*.conf attr { dns = 1.1.1.1, 9.9.9.9 } } }
```  


# Fortinet SSL VPN
```
sudo apt install network-manager-fortisslvpn network-manager-fortisslvpn-gnome
```