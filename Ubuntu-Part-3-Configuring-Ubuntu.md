Previous Part 2 - [[Installing Ubuntu on the VM|Ubuntu Part 2 Installing Ubuntu on the VM]]

In this post, we will configure the virtual machine so that it integrates better with the Windows host (guest additions) and can access the internet through the corporate proxy server.

1. Click on the Dash Home button on the launcher and type in Network
2. Select the Network option
3. Click on Network Proxy and change the "Method" to Manual
4. Enter the http, https and ftp proxy addresses as your proxies address and change the port to 8080  
[[configure-ubuntu-resources/Ubuntu configure network.jpg]]
5. Click on "Apply system wide"
6. Enter your user password that you created when installing Ubuntu  
[[configure-ubuntu-resources/Ubuntu configure network sudo.jpg]]
7. Click on the "Authenticate" button  
8. In a terminal window (ctrl-alt-t) type the command gksudo gedit /etc/apt/apt.conf and paste the following lines into the editor
    ```
    Acquire::http::proxy "http://user:password@yourproxyserver:8080/";
    Acquire::https::proxy "https://user:password@yourproxyserver:8080/";
    Acquire::ftp::proxy "ftp://user:password@yourproxyserver:8080/";
    ```
9. In order to get Windows DNS to resolve local Microsoft domains correctly (see [[http://ubuntuforums.org/showthread.php?t=2203197]] for an explanation) enter the following in the terminal
    ```bash
    gksudo gedit /etc/nsswitch.conf
    ```
10. Replace the line
    ```
    files mdns4_minimal [NOTFOUND=return] dns mdns4
    ```
    with
    ```
    files dns mdns4_minimal [NOTFOUND=return] mdns4
    ```
11. Re-start the Ubuntu virtual for the changes to take effect
12. If you want to bypass the proxy server for local environments, you will need to install gconf editor from the command line
    ```bash
    sudo apt-get update 
    sudo apt-get install dconf-tools
    dconf-editor
    ```
13. Navigate to system > proxy  
[[configure-ubuntu-resources/Ubuntu dconf editor.jpg]]
14. Edit the ignore-hosts value to add the address to be ignored
15. Close the Configuration Editor
16. The Virtual Machine should now be able to access the Internet via. the corporate proxy server.  You can test this out by going into the update manager (Dashboard home > Update Manager) or the update manager may have already appeared in the launcher bar.  If it hasn't, it is most likely that the proxy settings are not correct.  Double check that the /etc/apt/apt.conf file has the correct URLs, usernames and passwords  
[[configure-ubuntu-resources/Ubuntu configure update manager.jpg]]
17. Install all of the updates by clicking on the "Install Updates" button.  This will usually take a while, as there are a lot of updates to download after a first time install
18. At the completion of the first update, you will normally be prompted to re-start the virtual machine
19. Once the machine has re-started, install the virtual machine guest additions by select Devices > Insert Guest Additions CD image ... from the Virtual Machine window menu  
[[configure-ubuntu-resources/Ubuntu configure guest additions.jpg]]
20. Select to run the software  
[[configure-ubuntu-resources/Ubuntu configure guest additions run.jpg]]
21. Enter your user password that you created when installing Ubuntu
22. Press Enter in the terminal window when the install has completed
24. In a terminal window (ctrl-alt-T) type the command ```sudo usermod -a -G vboxsf user```. This will add your Ubuntu user to the shared folders group, allowing you to share folders between your host (Windows) and guest (Ubuntu)
25. Shutdown the virtual machine (but don't re-start)
26. In the VirtualBox Manager click on the Settings button for your virtual machine
27. Click on the Shared Folders option  
[[configure-ubuntu-resources/Ubuntu configure shared folders.jpg]]
28. Click on the folder icon and browse to which folder you want to share between Windows and Ubuntu.  Select the automount option, so that Ubuntu will automatically mount the share when it starts  
[[configure-ubuntu-resources/Ubuntu configure shared folders add.jpg]]
29. Click on "OK"
30. Restart the virtual machine.  Your shared folder will be available in Ubuntu in the /media/sf_junk directory (if you followed the naming in the example above).
31. You may also want to consider the following settings:
    * Brightness and lock (turn off the screen lock and switching the screen off)
    * Language Support (download the language support to get rid of the message that is displayed when you boot)

You should now have a Ubuntu virtual machine, with the following key features:

* Shared clipboard with the Windows host
* A shared directory for transferring files between Windows and Ubuntu
* Access to the internet

Next Part 4 - [[Software|Ubuntu Part 4 Software]]