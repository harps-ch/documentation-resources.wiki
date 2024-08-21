# OpenVPN
```
sudo apt install network-manager-openvpn network-manager-openvpn-gnome
```

# strongswann
strongSwan is an OpenSource IPsec-based VPN solution.

Install Network Manager strongSwan Plugin
```
sudo apt install network-manager-strongswan
```  

These packages are also needed to connect successfully
```
sudo apt-get install libstrongswan-extra-plugins libcharon-extra-plugins strongswan
```  

add the following to `/etc/strongswan.conf`
```
charon-nm { load_modular = yes send_vendor_id = yes plugins { include strongswan.d/charon/*.conf attr { dns = 1.1.1.1, 9.9.9.9 } } }
```  


# Fortinet SSL VPN
```
sudo apt install network-manager-fortisslvpn network-manager-fortisslvpn-gnome
```

# openConnect
```
sudo apt install network-manager-openconnect network-manager-openconnect-gnome
```

# Pulse

Pulse in not in software sources you need to download it

# NetExtender

got to https://www.sonicwall.com/products/remote-access/vpn-clients dowload the tar.gz version uncompress it and follow the readme

# L2TP
```
sudo apt install network-manager-l2tp network-manager-l2tp-gnome
```