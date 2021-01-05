
Download the tomcat from the link in the Prerequisites section and unpack it.  

Click on Magnifying glass and search for "servers" -> click on it: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/1.jpg)

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/2.jpg)

Click on the link to create a new server: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/3.jpg)

Choose tomcat v8.5 or v8 depending on which one you got -> click next: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/4.jpg)

Click browse and navigate to your tomcat folder:

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/5.jpg)

The folder has to contain "bin" folder, like in screenshot. Click "Select Folder":

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/6.jpg)

Pick 1.8 jdk from the list: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/7.jpg)

Click on GPMS-NGAC -> click on "Add": 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/8.jpg)

Click Finish after the project moved to "Configured" column:

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/9.jpg)

Right click on the project -> "Build Project": 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/10.jpg)

Left-click on tomcat and press start/restart button :

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/9.1.jpg)

Go ahead and visit the "localhost:8080/GPMS-NGAC/Login.jsp". Do no expect to login though as we still need to restore the database in the next section: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/TomcatInstallation/11.png)