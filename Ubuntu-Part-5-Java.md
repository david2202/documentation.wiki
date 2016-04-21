Previous Part 4 - [[Software|Ubuntu Part 4 Software]]

In this post, we will install a JDK and a JRE onto the Ubuntu workstation.  We will be installing the Oracle Java implementation, as it contains an implementation of JavaFX which is required by SpringSource ToolSuite.  These instructions are based on the following:

* [[Install Oracle Java JDK on Ubuntu Linux|http://www.wikihow.com/Install-Oracle-Java-JDK-on-Ubuntu-Linux]]
* [[How do I enable java in a web browser on Ubuntu Linux|http://www.java.com/en/download/help/enable_browser_ubuntu.xml]].

1. Download the 64 bit JDK installation for Linux from Oracle using the Chrome browser in your virtual, or saving it to the shared folder on your host
2. Open a terminal window in Ubuntu (ctrl-alt-T)
3. Change to the usr/local directory  
    ```bash
    cd /usr/local
    ```
4. Create a java directory  
    ```bash
    sudo mkdir java
    ```
5. Change to the java directory  
    ```bash
    cd java
    ```
6. Copy the java installation  
    ```bash
    sudo -r cp /media/sf_junk/jdk-7u51-linux-x64.tar.gz .
    ```
7. Unpack the archive  
    ```bash
    sudo tar zxvf jdk-7u51-linux-x64.tar.gz
    ```
8. Remove the archive  
    ```bash
    sudo rm jdk-7u51-linux-x64.tar.gz
    ```
9. Edit the global profile  
    ```bash
    gksudo gedit /etc/profile
    ```
10. Append the following lines to the end of the file  
    ```bash
    export JAVA_HOME=/usr/local/java/jdk1.7.0_51
    export PATH=$PATH:$JAVA_HOME/bin
    ```
11. Exit and save
12. Inform Ubuntu where the Oracle JRE/JDK is located with the commands  
    ```bash
    sudo update-alternatives --install "/usr/bin/java" "java" "/usr/local/java/jdk1.7.0_51/bin/java" 1
    sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/local/java/jdk1.7.0_51/bin/javac" 1
    sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/local/java/jdk1.7.0_51/bin/javaws" 1
    ```
13. Inform Ubuntu that the Oracle JRE/JDK is the default java  
    ```bash
    sudo update-alternatives --set java /usr/local/java/jdk1.7.0_51/bin/java
    sudo update-alternatives --set javac /usr/local/java/jdk1.7.0_51/bin/javac
    sudo update-alternatives --set javaws /usr/local/java/jdk1.7.0_51/bin/javaws
    ```
14. Reload the system wide profile  
    ```bash
    . /etc/profile
    ```
15. Check the JAVA_HOME is set correctly  
    ```bash
    echo $JAVA_HOME
    ```
16. Check the PATH is set correctly  
    ```bash
    echo $PATH
    ```
17. Check the java version  
    ```bash
    java -version
    ```
18. Check the java compiler version  
    ```bash
    javac -version
    ```
19. Change to the JRE security directory  
    ```bash
    cd $JAVA_HOME/jre/lib/security/
    ```
20. Import the corporate certificates that you saved in the previous post into the trust store  
    ```bash
    sudo $JAVA_HOME/bin/keytool -importcert -keystore cacerts -storepass changeit -file "/home/david/Corporate.pem"
    ```
21. Create a plugins directory for Chrome  
    ```bash
    sudo mkdir -p /opt/google/chrome/plugins
    ```
22. Change to the plugins directory  
    ```bash
    cd /opt/google/chrome/plugins
    ```
23. Create a symbolic link  
    ```bash
    sudo ln -s $JAVA_HOME/jre/lib/amd64/libnpjp2.so
    ```
24. Re-start Chrome if it is already running
25. Test whether java is working using the link http://www.java.com/en/download/installed.jsp
26. Click on the "Verify Java Version" button
27. Click on the "Run this time" button below the address bar  
[[ubuntu-java-resources/Java chrome verify.jpg]]
28. Enter your corp credentials (including domain=corp)  
[[ubuntu-java-resources/Java chrome run applet.jpg]]
29. Click on the "Run" button  
[[ubuntu-java-resources/Java chrome congrats.jpg]]
30. You should see the Congratulations page​
