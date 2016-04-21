This post will detail what to do if you require more space on your virtual disk than what you originally allocated when you created the virtual machine.  This involves:

* Resizing the virtual disk to make it bigger
* Re-organising the partitions on the disk so that you can allocate the space where you want it

There is an element of risk in this operation, as we will be restructuring the disk, so you may wish to make a backup or clone your virtual machine before doing this.

1. Resizing a virtual disk currently cannot be performed from within the graphical Virtual Box manager.  You will need to open a Windows command prompt and setup the path to the vboxmanage utility  
    ```
    path=%PATH%;C:\Program Files\Oracle\VirtualBox
    ```
2. List out all of the disk image files that Virtual Box has registered, and note the UUID of the one that you wish to resize  
    ```
    vboxmanage list hdds
    ```
3. Resize the disk to the desired size (in MB)  
    ```
    vboxmanage modifyhd 5c1a9326-2469-47a2-a7be-3e40c3fe0dc5 --resize 50000
    ```
4. From the VirtualBox Manager GUI, go into the settings of your virtual machine and in Storage mount the Ubuntu installation CD image.  Make sure that it is the first CD in the list  
Ubuntu Resize mount CD.jpg
5. Click on OK
6. Click on Start to boot the virtual machine
7. The virtual machine should now boot from the installation CD which will eventually get you to the Welcome screen  
Ubuntu Install welcome.jpg
8. Click on "Try Ubuntu"
9. This will take you into Ubuntu, but running entirely from the installation CD
10. Click on the Dash Home button and type "gparted"
11. Click on the GParted Partition Editor application  
Ubuntu Resize gparted.jpg
12. You should have your partitions as they were before and a large amount of unallocated space which corresponds to the increase in the size of your disk
13. Right click on the linux-swap partition (/dev/sda5 above) and select "Swapoff"
14. Right click on the extended partition that is the parent of the linux-swap partition (/dev/sda2 above) and select "Resize/Move"
15. In the graphical display, drag the right hand edge of the partition box all the way to the right to occupy all of the unallocated space  
Ubuntu Resize gparted extended.jpg
16. Click on the "Resize/Move" button (this doesn't actually apply the change) and your partition map should now look like  
Ubuntu Resize gparted extended 2.jpg
17. Right click on the linux-swap partition (/dev/sda5 above) and select "Resize/Move"
18. In the graphical display drag the entire white box all the way to the right, which is moving the swap partition to the end of the free space  
Ubuntu Resize gparted swap.jpg
19. Click on the "Resize/Move" button (this doesn't actually apply the change), accept the warning and your partition map should now look like  
Ubuntu Resize gparted swap 2.jpg
20. Right click on the extended partition (/dev/sda2 above) and select "Resize/Move"
21. In the graphical display, drag the left hand edge of the partition box as far to the right as it will go  
Ubuntu Resize gparted extended 3.jpg
22. Click on the "Resize/Move" button (this doesn't actually apply the change), accept the warning and your partition map should now look like
Ubuntu Resize gparted extended 4.jpg
23. Click on the Apply All Operations icon (green tick) and click "Apply" to confirm (this is the point of no return, up until now no changes have been made)
24. Hopefully the operations complete successfully and you can click on "Close" in the status dialog
25. Right click on the ext4 partition (/dev/sda1 above) and select "Resize/Move"
26. In the graphical display, drag the right hand edge of the partition box all the way to the right to occupy all of the unallocated space  
Ubuntu Resize gparted ext4.jpg
27. Click on the "Resize/Move" button (this doesn't actually apply the change) and your partition map should now look like  
Ubuntu Resize gparted ext4 2.jpg
28. Click on the Apply All Operations icon (green tick) and click "Apply" to confirm
29. Hopefully the operations complete successfully and you can click on "Close" in the status dialog
30. The additional space has now been allocated to the first partition.  You can now shut down Ubuntu
31. Make sure that the CD image has been unmounted in the setting for the Virtual Machine
32. Start the virtual machine
33. Open a terminal window (ctrl-alt-T)
34. Type the following  
    ```bash
    df
    ```
35. You should see the additional space in your filesystem.  Alternately, click on the Dash Home button and type "disk"
36. Select "Disk Usage Analyser".  This will show you a graphical representation of the free space available
