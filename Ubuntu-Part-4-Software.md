Previous Part 3 - [[Configuring Ubuntu|Ubuntu Part 3 Configuring Ubuntu]]

In this post, we will customise the software that is installed with Ubuntu.  This will involve the following:

* Install Chrome as the default browser.  Chrome seems to deal with corporate proxy servers better than Firefox, which keeps asking for your password on every request
* Remove Firefox (optional) - you might want to keep it for cross browser testing
* Remove OpenOffice (optional)
* Remove Thunderbird mail client (optional)
* Remove Rhythmbox music player (optional)
* Remove Shotwell photo manager (optional)

1. You will need to download a copy of Chrome for 64 bit Linux
2. Copy the installer to the shared drive that you setup in the previous post (in my case this was C:\junk)
3. Optional - take a snapshot of your virtual machine so that you can revert in case anything goes wrong
4. In your virtual machine, browse to the shared folder (in my case this is /media/sf_junk)
5. Double click on the the Chrome installer (it will be named something like google-chrome-stable_current_amd64.deb.  
[[ubuntu-software-resources/Ubuntu software chrome.jpg]]
6. Click on "Install"
7. Enter your password when prompted
8. Wait for the install to complete.  When completed, click on the Dashboard Home on the launcher bar and type chrome
9. Launch chrome by clicking on the icon
10. (Optional) Right click on the Chrome icon in the launcher bar and select "Lock to launcher"
11. Select if you want to make Chrome the default browser (recommended)
12. You should now be prompted to enter your proxy credentials.  The proxy server should already be the correct one  
[[ubuntu-software-resources/Ubuntu software chrome proxy.jpg]]
13. Click on "Log in"
14. Initially, you will get an error like the following as we haven't configured Chrome with the certificates that the Bluecoat proxy is using for SSL  
[[ubuntu-software-resources/Ubuntu software chrome cert warn.jpg]]
15. Click on the padlock in the address bar in chrome  
[[ubuntu-software-resources/Ubuntu software chrome cert.jpg]]
16. Click on "Certificate information"  
[[ubuntu-software-resources/Ubuntu software chrome cert general.jpg]]
17. Click on the "Details" tab and highlight the "Australian Postal Corporation" certificate  
[[ubuntu-software-resources/Ubuntu software chrome cert details.jpg]]
18. Click on the "Export..." button  
[[ubuntu-software-resources/Ubuntu software chrome cert save.jpg]]
19. Change the name to "Your Corporation.pem" and the format to "Base64-encoded ASCII, certificate chain"
20. Click on "Save"
21. Click on "Close" to close the certificate viewer
22. Select Edit > Preferences from the Chrome menu (or browse to chrome://settings)  
[[ubuntu-software-resources/Ubuntu software chrome settings.jpg]]
23. Scroll down to the bottom and click on "Show advanced settings"  
[[ubuntu-software-resources/Ubuntu software chrome settings advanced.jpg]]
24. Scroll down to the HTTPS/SSL section and click on "Manage certificates"
25. Click on the "Authorities" tab  
[[ubuntu-software-resources/Ubuntu software chrome manage certs advanced.jpg]]
26. Click on the "Import..." button
27. Browse to the location where you saved the certificate above, select the certificate and click "Open"  
[[ubuntu-software-resources/Ubuntu software chrome cert trust.jpg]]
28. Check all of the checkboxes and click "OK"
29. Close the settings tab in Chrome
30. You should now be able to refresh the tabs that contained the certificate error before and they should load successfully
31. The chrome installer automatically adds the chrome update source to the update manager.  Unfortunately, the corporate proxy server blocks this site which will cause all automatic updates to fail.  To fix this, you need to run the Update Manager, click on "Settings..." and untick Google in the "Other Software" tab.  Click on the "Check" button to make sure it has worked.

# Optional Steps
1. Using the Software Centre from the launcher bar you can search for and remove the following components
    * Firefox Web Browser
    * Ubufox extensions for Firefox
    * Thunderbird mail
    * LibreOffice Draw
    * LibreOffice Math
    * LibreOffice Impress
    * LibreOffice Calc
    * LibreOffice Writer
    * Rhythmbox music player
    * Shotwell photo manager
2. Alternately you can remove this software from the terminal (ctrl-alt-T), which will also remove any configuration files so is a more thorough way of getting everything in one hit:

    ```bash
    sudo apt-get --purge remove firefox firefox-locale-en thunderbird libreoffice-draw libreoffice-math libreoffice-impress libreoffice-calc libreoffice-core libreoffice-l10n-en-gb libreoffice-l10n-en-za rhythmbox rhythmbox-data librhythmbox-core5 shotwell
    sudo apt-get autoremove
    ```

Next Part 5 - [[Java Installation|Ubuntu Part 5 Java]]
