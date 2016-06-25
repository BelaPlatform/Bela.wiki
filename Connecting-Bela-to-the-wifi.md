We tested Bela with the NETGEAR A6100-100PES AC600 802.11AC wifi dongle. Here are the steps needed in order to get it to work on your Bela.

* Connect your wifi USB dongle, run
````
$ lsusb
````
on the board to make sure it shows up correctly. If it does not, reboot your device.
If you have an old Bela image (before v0.1) and want to use the NETGEAR A6100-100PES AC600, then go through the driver installation below first. Otherwise, just go through the Network setup.

###Network setup
edit the /etc/network/interfaces
````
# WiFi Example
 auto wlan0
 iface wlan0 inet dhcp
     wpa-ssid "yourNetworkName"
     wpa-psk  "yourNetworkPassword"
````
* run 
````
$ /etc/init.d/networking restart
````
* verify by running
````
$ ifconfig wlan0
````
that your device is working and has an IP address

### Driver setup 
(note: you do not need this section if you have a 0.1 Bela image or above, we keep it here for reference on how we did it).
* Download the pre-compiled archive containing the drivers and uncompress it on your BeagleBone 
````
$ tar -xvf rtl8812AU-bela.tar && cd rtl8812AU-bela && make install
````
* enable the driver module
````
$ modprobe 8812au
````
* add the following line at the bottom of the `/etc/ssh/sshd_config` file:
````
UseDNS no
````
make sure you do it right, otherwise you will not be able to ssh into the device.
