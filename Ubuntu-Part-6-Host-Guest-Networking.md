Previous Part 5 - [[Java|Ubuntu Part 5 Java]]

In this post we will look at the various options for accessing your Ubuntu guest from your Windows host.

In the initial creation of the virtual machine in part 1, we setup the network adapter as NAT.  This means that our Ubuntu guest can see everything on the host network, but machines on the host network can't see the guest.  This is the easiest type of network to setup, as the networking is all handled by Virtual Box and the host network doesn't know anything about your virtual machine.  The drawback is that you can't access your virtual machine from the host.

There are a couple of ways around this:

* Port forwarding on the existing NAT network adapter
* Creating a new "host-only" network adapter so that hosts and guests can see each other
* Creating a new "bridged" network adapter so that the guest is a first class member of the network (not recommended for security reasons at corporates)

# NAT Port Forwarding
1. To begin with, we will look at port forwarding and NAT.  If you only have a small number of guest ports that you want to access from your host, then you can define port forwarding rules
2. While the virtual machine is running, and not in full screen mode, hover over the network icon in the bottom status bar and take note of the IP address  
[[ubuntu-vm-network-resources/Ubuntu VM network IP.jpg]]
3. In the VirtualBox Manager, open the Settings for the virtual machine that you wish to access
4. Click on Network
5. Click on "Port Forwarding" for Adapter 1  
[[ubuntu-vm-network-resources/Ubuntu VM network port forward.jpg]]
6. Create a new rule to forward TCP IP traffic from a port on 127.0.0.1 to the desired port on the virtual machine IP address that you noted above
7. Click on OK
8. Click on OK
9. This should take effect immediately (i.e. you don't need to restart Ubuntu).  In the example above, if I use a browser to access http://localhost:8080/ then I am actually accessing the web application running on port 8080 of my guest VM

# Host Only Network
1. Shut down the virtual machine
2. In the VirtualBox Manager, open the Settings for the virtual machine that you wish to access
3. Click on Network
4. Click on the Adapter 2 tab  
[[ubuntu-vm-network-resources/Ubuntu VM network host only.jpg]]
5. Check "Enable network adapter"
6. Set Attached to to "Host-only Adapter"
7. Click on OK
8. Click on OK
9. Re-start the Ubuntu guest
10. When you hover over the network icon in the Virtual Box status bar, you should now see that there are two IP addresses, one for NAT and one for host only  
[[ubuntu-vm-network-resources/Ubuntu VM network IP host only.jpg]]
11. Take a note of the host only IP address (192.168.56.101). Alternately, opening a terminal (ctrl-alt-T) and issue the command  

    ```bash
    ifconfig
    ```
and note the IP address for the eth1 interface
12. You can now use this IP address on your host machine (and any other virtuals) to access this virtual machine.  In my case. I can browse to http://192.168.56.101:8080/ to access a web application running on port 8080 of my guest VM (remembering to add 192.168.56.* to the browser proxy bypass list)
13. Note that the guests are only accessible in this way from the host and other guests i.e. they are not accessible from anywhere else on the corporate network
14. On the host, you can find out the host only network adapter IP address by opening a command prompt and using the command  

    ```bash
    ipconfig
    ```
and noting the IP address for the VirtualBox Host-Only Network
15. Note that if you are trying to use a browser to access either the host or guest, you will need to add the IP address to the proxy bypass list. See [[part 3|Ubuntu Part 3 Configuring Ubuntu]].
