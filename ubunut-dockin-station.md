Sometimes dockin won't work out of the box, for them to work you need to install display-link.

You can find download the [keyring](https://www.synaptics.com/sites/default/files/Ubuntu/pool/stable/main/all/synaptics-repository-keyring.deb) and the run 
```
sudo apt install ./Downloads/synaptics-repository-keyring.deb
```

then update sources 
```
sudo apt update
```

then install drivers
```
sudo apt install displaylink-driver
```

Finally, after a reboot your dockin should fully work