Bela shows up as a network interface on the host computer. Through this network interface you can access the IDE, and `ssh` on to the board. Starting from [Bela image v0.3.5](https://github.com/BelaPlatform/bela-image-builder/releases/), released in July 2018, it actually shows up as one or even **two** network interfaces.
Each of these interfaces will have a distinct range of IP addresses: 192.168.7.x or 192.168.6.x. On each of these networks, the IP of the host (your computer!) will end with 1, while the IP address of the board will end with 2.
The boards can also be found (assuming your OS has the relevant mDNS/Bonjour/Avahi services installed) at the hostname bela.local (though sometimes to get it to work on the browser you need the full path: http://bela.local/.

#### Changelog 

Versions of the Bela image < 0.3.5 will only show up at 192.168.7.2, only through a `RNDIS` interface, so they will need the HORNDiS drivers on macos. Versions >= 0.3 should work on Windows without drivers. Versions < 0.3 will not respond at the bela.local address.

### Why multiple interfaces?

Well, it turns out that macos and Windows both support a specific class of USB networking devices out of the box, without the need for installing additional drivers. As you'd expect, this means that they support without drivers two **different** classes of the device. An `RNDIS` device will work fine on Windows without drivers, or on Mac using HORNDiS; an `ECM` device will work fine on macos >=10.9. By providing two separate interfaces via USB, we can guarantee that at least one of the two will work fine on the host operating system without need for drivers, except for rare cases (e.g.: macos < 10.9).

#### OS / interfaces:

On Linux, both interfaces should show up as two separate interfaces, so both 192.168.7.x and 192.168.6.x. In many cases it will also work as http://bela.local/ .
On macos 10.9 and above, without the HORNDiS drivers installed, the 192.168.7.x will show up without need for drivers.
On any version of macos (that we could test, probably as far back as 10.7), with a working HORNDiS driver installed, it will (also?) show up as 192.168.6.x. It always works at http://bela.local/ .
On Windows (Vista and above) it will show up as 192.168.6.x, without need for drivers. It rarely works at http://bela.local/ .

### The magic in the numbers

#### IPs

On the board (again, after image v0.3.5), the RNDIS device will show up as network interface `usb0`, while the `ECM` device will be `usb0`. The IP addresses of the boards on each of the `usbX` networks are set in `/etc/network/interfaces`:
```
# USB RNDIS gadget (Windows / Linux compatible)
auto usb0
iface usb0 inet static
    address 192.168.6.2
    netmask 255.255.255.0
    network 192.168.6.0

# USB ECM gadget (macOS / Linux compatible)
auto usb1
iface usb1 inet static
    address 192.168.7.2
    netmask 255.255.255.0
    network 192.168.7.0
```

At the same time as self-assigning an IP address, the board runs a `DHCP` server, to be able to assign an IP address to the host computer. This is set in `/etc/dhcp/dhcpd.conf`, for each subnetwork corresponding to the separate interfaces:
```
subnet 192.168.7.0 netmask 255.255.255.0 {
        range 192.168.7.1;
}

subnet 192.168.6.0 netmask 255.255.255.0 {
        range 192.168.6.1;
}
```

#### MAC addresses



### How to change the IP address(es)

From the above it should now be clear that in order to change the IP address of the board, and still have it play well with the host, you have to make changes in at least two places:
`/etc/network/interfaces`, to change the self-assigned address, and `/etc/dhcp/dhcpd.conf` to change the range of IP addresses given out by the `DHCP` server.

For instance, if you want a board to show up at 192.168.8.2 on the ECM interface `usb1` (the interface automatically recognized on modern versions of macos), and the host to be assigned 192.168.8.1, you would do something like this:
edit the relevant part of `/etc/network/interfaces`, turning  all the `192.168.7.` into `192.168.8.`:
```
# USB ECM gadget (macOS / Linux compatible)
auto usb1
iface usb1 inet static
    address 192.168.8.2
    netmask 255.255.255.0
    network 192.168.8.0
```
and similarly for `/etc/dhcp/dhcpd.conf`:
```
subnet 192.168.8.0 netmask 255.255.255.0 {
        range 192.168.8.1;
}
```

### Using multiple Bela boards at the same time

If you want to use multiple Belas at the same time, you should make sure that each of them responds to a different IP address and that its DHCP server is set appropriately as explained above. If your operating system's driver can handle multiple devices of the same class then, you should be able to access them together. Under macos you should use the ECM -class devices (the HORNDiS driver does not support multiple devices at the same time). Not sure about the RNDIS driver on Windows or both drivers on Linux?

### A note on DHCP

You don't actually need the DHCP server. As an advanced setting, you could even disable the DHCP server altogether and simply set your host to a fixed IP address (by changing your network settings on the host). One reason why you may want to do this is to get the board to show up more quickly on the host after boot, especially if under heavy CPU load (e.g.: with a Bela program running at startup).

### A short-lived bug

On v0.3.5, the two 