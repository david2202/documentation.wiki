This is the first in a series of posts that describes how to create and install an Ubuntu virtual machine on a corporate Windows desktop.  Firstly, why would you want to do this?  There are a few reasons:

* You prefer the power of the Linux environment for development, with features such as a superior shell
* You want to develop under a single user account with full access rights to the machine
* You want to take advantage of virtualisation features such as being able to snapshot your development environment
* You want the flexibility to create multiple virtual machines for different purposes without cluttering up your Windows environment
* You want to share your virtual machine image with others to speed up environment setup or assist with demonstrations etc.

This first post will deal with installing Oracle Virtual Box and creating an empty virtual machine ready to install Ubuntu.

1. Edit the BIOS settings on your machine to enable VT-x virtualisation technology.  This will enable you to create multi CPU virtual machines in Virtual Box.  To do this you need to reboot your machine, and press the appropriate button on the boot screen to get you into the BIOS settings
2. Reboot your machine with the new BIOS setting
3. Download Oracle Virtual Box from [[https://www.virtualbox.org/wiki/Downloads]] and install using an admin account
4. Start Virtual Box and from the main window, click New to create a new virtual machine
5. Give your machine a name, and set the Type to "Linux" and the Version to "Ubuntu (64 bit)"​  
    [[create-virtual-machine-resources/New Ubuntu VM.jpg]]
6. Click on the "Next" button
7. Select your amount of RAM to allocate to the virtual machine.  Ubuntu is much lighter on RAM than Windows, so I would start with 1GB  
    [[create-virtual-machine-resources/New Ubuntu VM Memory.jpg]]
8. Click on the "Next" button
9. Select the "Create a virtual hard drive now" radio button  
    [[create-virtual-machine-resources/New Ubuntu VM Hard drive.jpg]]
10. Click on the "Create" button
11. Select the Hard drive file type (I accept the default of Virtual Disk Image) but you may want to use one of the others if you want compatibility with other virtualisation programs.  
    [[create-virtual-machine-resources/New Ubuntu VM Hard drive type.jpg]
12. Click on the "Next" button
13. Select whether you want the disk space to be allocated up front (Fixed size) or grow dynamically as the storage requirements of the virtual machine increase.  This is a trade off between space and performance, with Fixed size using more space but performing better.  
    [[create-virtual-machine-resources/New Ubuntu VM Hard drive storage.jpg]]
14. Click on the "Next" button
15. Set the appropriate size for your new hard disk.  This will depend on the type of work that you want to perform on the machine later.  You can always extend this size in the future if required.  
    [[create-virtual-machine-resources/New Ubuntu VM Hard drive size.jpg]]
16. Click on the "Create" button and you should now have a basic virtual machine shown in the VirtualBox Manager
17. To adjust some of the other virtual machine settings, click on the Settings button
18. In the General category, you may want to go to the Advanced tab and enable the shared clipboard.  This will allow you to Cut/Copy/Paste between the host (Windows) and the guest (Ubuntu).
19. In the System category, you may want to go into the Processor tab and increase the number of CPUs (cores) allocated to the virtual machine.  I have allocated 4 cores.  Note that if you haven't enable VT-x in your BIOS (step 1) you won't be able to increase the number of CPUs beyond 1.
20. In the Display category, you may want to go into the Video tab and enable 3D Acceleration.  This gives you more pleasing video effects in Ubuntu

So now you have an empty virtual machine, ready to have the operating system installed.  

Next Part 2 - [[Installing Ubuntu on the VM|Ubuntu Part 2 Installing Ubuntu on the VM]]
