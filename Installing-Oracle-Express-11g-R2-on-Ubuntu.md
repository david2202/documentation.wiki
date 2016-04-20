The machine requirements for ​Oracle are quite specific, and it will not install successfully on an "Out of The Box" Ubuntu installation.  I have successfully installed on a VM with 1GB RAM, but there are special requirements for:

* A larger swap space of at least 2GB
* To be installed on an ext3 partition

To satisfy these requirements, you have two options:

1. Resize an existing installation
1. Create a new customised installation

You can resize an existing installation by booting off of the Ubuntu install image used in part 2 and selecting "Try Ubuntu".  Once Ubuntu has loaded, using the GParted partition editor to resize the existing partions and create a new ext3 partition.  To do this you might have to right click on the swap partition and select "Swapoff".

This post will assume that you are creating a new customised installation.

This post is based on the instructions at [https://community.oracle.com/message/9950220](https://community.oracle.com/message/9950220).

1. Download Oracle Express for Linux 64bit from here (you will need to create an Oracle account if you don't have one).  Save the file to the directory that is shared between the host and the guest (see part 3)
2. Follow the instructions in part 1 and part 2 up until the point that you get to:  
    [[oracle-ubuntu-install-resources/Ubuntu Install type.jpg]]
3. Select "Something else" and click "Continue"  
    [[oracle-ubuntu-install-resources/Ubuntu Install partition.jpg]]
4. Click on "New partition table..."
5. Click on "Continue" to get past the warning that you will destroy everything
6. Click on the free space line, and then click on "Add..."  
    [[oracle-ubuntu-install-resources/Ubuntu Install partition ext4.jpg]]
7. Create a primary ext4 partition mounted at / as shown above and click on "OK"  
    [[oracle-ubuntu-install-resources/Ubuntu Install partition ext3.jpg]]
8. Create a primary ext3 partition mounted at /u01 as shown above and click on "OK"  
    [[oracle-ubuntu-install-resources/Ubuntu Install partition swap.jpg]]
9. Create a logical swap partition as shown above and click on "OK".  
    [[oracle-ubuntu-install-resources/Ubuntu Install partition complete.jpg]]
10. You should now have a partition table that looks like that shown above.  Click on "Install Now"
11. Follow the remaining steps from part 2 and part 3
12. If you want to be able to access Oracle from your host and other guests, follow the instructions in part 8 to setup a host only network adapter
13. Start Ubuntu
14. Open a terminal window (ctrl-alt-T)
15. Issue the following command to install the pre-requisite software

    ```bash
    sudo apt-get install alien libaio1 unixodbc
    ```

16. Switch to the root user

    ```bash
    sudo su -
    ```

17. Copy and paste the following directly into the terminal window

    ```bash
    cat > /etc/sysctl.d/60-oracle.conf <<-EOF
    # Oracle 11g XE kernel parameters
    fs.file-max=6815744
    net.ipv4.ip_local_port_range=9000 65500
    kernel.sem=250 32000 100 128
    # kernel.shmmax=429496729
    kernel.shmmax=107374183
    EOF
    ```

18. Note that the kernal.shmmax property is the total amount of RAM available to a single process.  As Oracle Express as a limit of 1GB the above should be sufficient
19. Load the new kernel parameters

    ```bash
    sudo service procps start
    sudo sysctl -q fs.file-max
    sudo sysctl -q kernel.shmmax
    sudo sysctl -q net.ipv4.ip_local_port_range
    sudo sysctl -q kernel.sem
    ```

20. If you built the virtual machine from scratch following the instructions above, you should already have an ext3 partition mounted at /u01.  If you didn't, and you resized/moved/created a new ext3 partition for the install using gparted then you need to ensure that it is automatically mounted

    ```bash
    uuid=`blkid | grep ext3 | awk '{print $2}'`
    uuid=`echo $uuid | tr -d '\042'`
    echo $uuid
    echo "$uuid  /u01  ext3  errors=remount-ro 0 1" >> /etc/fstab
    reboot
    ```

21. Open a terminal window (ctrl-alt-T) and verify the u01 filesystem

    ```bash
    df -h /u01
    ```

22. Oracle 11gR2 XE under Ubuntu 11.10 will result in "ORA-00845: MEMORY_TARGET not support on this system" either at Oracle database startup or during the initial installation. Ubuntu 11.10 and later uses a new version of the "systemd" system and session manager and has migrated away from /dev/shm and other common directories in favor of /run.
There are several ways how to address the problem. You can either enable /dev/shm shared memory, or change the default memory management of Oracle 11g from AMM (Automatic Memory Management) to ASMM (Automatic Shared Memory Management) as it was in used the previous 10g version. Since AMM is one of the new features of 11g, the following will show you how to make to make AMM work.
23. Switch to the root user

    ```bash
    sudo su -
    ```

24. Copy and paste the following directly into the terminal window (note that this is slightly different for Ubuntu 12.04 from what is in the online instructions linked above)

    ```bash
    cat > /etc/init.d/oracle-shm <<-EOF
    #! /bin/sh
    # /etc/init.d/oracle-shm
    #
    #
    case "\$1" in
      start)
        echo "Starting script /etc/init.d/oracle-shm"
        # Run only once at system startup
        if [ -e /dev/shm/.oracle-shm ]; then
          echo "/dev/shm is already mounted, nothing to do"
        else
          rm -f /dev/shm
          mkdir /dev/shm
          mount --move /run/shm /dev/shm
          mount -B /dev/shm /run/shm
          touch /dev/shm/.oracle-shm
        fi
        ;;
      stop)
        echo "Stopping script /etc/init.d/oracle-shm"
        echo "Nothing to do"
        ;;
      *)
        echo "Usage: /etc/init.d/oracle-shm {start|stop}"
        exit 1
        ;;
    esac
    #
    ### BEGIN INIT INFO
    # Provides:          oracle-shm
    # Required-Start:    $remote_fs $syslog
    # Required-Stop:     $remote_fs $syslog
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6 
    # Short-Description: Bind /run/shm to /dev/shm at system startup.
    # Description:       Fix to allow Oracle 11g use AMM.
    ### END INIT INFO
    EOF
    ```

25. Install the oracle-shm script and restart

    ```bash
    chmod 755 /etc/init.d/oracle-shm
    update-rc.d oracle-shm defaults 01 99
    reboot
    ```

26. Open a terminal window (ctrl-alt-T) and verify that /dev/shm is now mounted

    ```bash
    sudo cat /etc/mtab | grep shm
    ```
    should return
    ```
    none /dev/shm tmpfs rw,nosuid,nodev 0 0
    /dev/shm /run/shm none rw,bind 0 0
    ```

27. Check the available shared memory space (this should be 50% of the available RAM)

    ```bash
    sudo df -h /run/shm
    ```

28. The Oracle installer is distributed as an RPM which is not suitable for use with Ubuntu which is Debian based.  The following commands will unzip the download and convert the RPM to a debian installer

    ```bash
    unzip /media/sf_junk/Ubuntu\ setup\ files/oracle-xe-11.2.0-1.0.x86_64.rpm.zip
    cd Disk1
    sudo alien --to-deb --scripts oracle-xe-11.2.0-1.0.x86_64.rpm
    rm oracle-xe-11.2.0-1.0.x86_64.rpm
    ```

29. The following needs to be set for compatability with the installer

    ```bash
    sudo ln -s /usr/bin/awk /bin/awk
    sudo mkdir /var/lock/subsys
    ```

30. Ubuntu uses different tools to manage services and system startup scripts. The "chkconfig" tool required by the Oracle installer is not available in Ubuntu. The following will create a file to simulate the "chkconfig" tool.  Switch to the root user

    ```bash
    sudo su -
    ```

31. Paste the following directly into the terminal window

    ```bash
    cat > /sbin/chkconfig <<-EOF
    #!/bin/bash
    # Oracle 11gR2 XE installer chkconfig hack for Debian based Linux (by dude)
    # Only run once.
    echo "Simulating /sbin/chkconfig..."
    if [[ ! \`tail -n1 /etc/init.d/oracle-xe | grep INIT\` ]]; then
    cat >> /etc/init.d/oracle-xe <<-EOM
    #
    ### BEGIN INIT INFO
    # Provides:                  OracleXE
    # Required-Start:        \\\$remote_fs \\\$syslog
    # Required-Stop:        \\\$remote_fs \\\$syslog
    # Default-Start:            2 3 4 5
    # Default-Stop:            0 1 6
    # Short-Description:   Oracle 11g Express Edition
    ### END INIT INFO
    EOM
    fi
    update-rc.d oracle-xe defaults 80 01
    EOF
    ```

32. Exit root

    ```bash
    exit
    ```

33. Set the correct execute permissions

    ```bash
    sudo chmod 755 /sbin/chkconfig
    ```

34. Run the Oracle installer

    ```bash
    sudo dpkg --install ./oracle-xe_11.2.0-2_amd64.deb
    ```

35. Complete the configuration

    ```bash
    sudo /etc/init.d/oracle-xe configure
    ```

36. In most cases (except password) accept the default values unless you have a reason to change them

    ```bash
    HTTP port: 8080
    DB Listener port: 1521
    Start on boot: Y
    ```

37. A successful configure looks as follows

    ```
    Starting Oracle Net Listener...Done
    Configuring database...Done
    Starting Oracle Database 11g Express Edition instance...Done
    Installation completed successfully.
    ```

38. Set a password for the oracle user account

    ```bash
    sudo passwd oracle
    ```

39. In order to use sqlplus and other tools, the Oracle account requires specific environment variables. The following will set these variables automatically at every Oracle login:

    ```bash
    su - oracle
    cp /etc/skel/.bash_logout ./
    cp /etc/skel/.bashrc ./
    cp /etc/skel/.profile ./
    echo "" >>./.profile
    echo '. /u01/app/oracle/product/11.2.0/xe/bin/oracle_env.sh' >>./.profile
    ```

40. By default, the Oracle Database XE graphical user interface is only available at the local server, but not remotely. The following will enable remote logins:

    ```bash
    su - oracle
    sqlplus / as sysdba
    SQL> EXEC DBMS_XDB.SETLISTENERLOCALACCESS(FALSE);
    exit
    ```

41. The Oracle XE menu under the previous Gnome Classic desktop shows several useful scripts to backup the database, start and stop the database, etc. Under the Unity based desktop this menu is not available. Perform the following steps to modify and copy the scripts as outlined below. The start and stop database scripts will also be modified to perform a progress feedback. Switch to the root user

    ```bash
    sudo su -
    ```

42. Convert desktop files

    ```bash
    cd /usr/share/applications
    sed -i 's/Categories.*/Categories=Database;Office;Development;/g' oraclexe*
    sed -i 's/MultipleArgs/X-MultipleArgs/g' oraclexe*
    sed -i 's/MimeType.*/MimeType=application\/x-database/g' oraclexe*
    sed -i 's/.png//g' oraclexe*
    sed -i 's/Terminal=false/Terminal=true/g' oraclexe-startdb.desktop
    sed -i 's/Terminal=false/Terminal=true/g' oraclexe-stopdb.desktop
    ```

43. Fix the launcher scripts to work with chrome

    ```bash
    cd /u01/app/oracle/product/11.2.0/xe/config/scripts
    sed -i 's/for i in/for i in google-chrome-stable/' gettingstarted.sh
    sed -i 's/for i in/for i in google-chrome-stable/' gotoonlineforum.sh
    sed -i 's/for i in/for i in google-chrome-stable/' readdocumentation.sh
    sed -i 's/for i in/for i in google-chrome-stable/' registerforonlineforum.sh
    ```

44. Exit from the root user and switch to the oracle user

    ```bash
    exit
    su - oracle
    ```

45. Modify database start and stop scripts

    ```bash
    cd /u01/app/oracle/product/11.2.0/xe/config/scripts
    cp startdb.sh start.sh_orig
    cp stopdb.sh stopdb.sh_orig
    sed -i 's/>.*//g' startdb.sh
    sed -i 's/>.*//g' stopdb.sh
    ```

46. You will need SYSDBA privileges and set Oracle environment variables in order to use your regular user account. Login to your regular user account:

    ```bash
    su - david
    ```

47. Add yourself to the dba group

    ```bash
    sudo usermod -a -G dba david
    ```

48. Update your profile to automatically set the necessary Oracle environment variables

    ```bash
    echo "" >>./.profile
    echo '. /u01/app/oracle/product/11.2.0/xe/bin/oracle_env.sh' >>./.profile
    ```

49. Update your Desktop folder to contain useful Oracle XE scripts

    ```bash
    cp /usr/share/applications/oraclexe* ~/Desktop
    chmod 750 ~/Desktop/oraclexe*
    ```

50. To verify success re-login and try "sqlplus"

    ```bash
    sqlplus / as sysdba
    ```

51. Cleanup the installer

    ```bash
    rm -rf ~/Disk1
    sudo rm /sbin/chkconfig 
    ```

52. For tips and troubleshooting, refer to the original instructions [here](https://community.oracle.com/message/9950220).
