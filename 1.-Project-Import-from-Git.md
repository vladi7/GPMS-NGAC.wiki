After the installation of Eclipse is complete, open eclipse, choose the workspace (default is fine), and do file -> import: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/1.jpg)

After that, in this window select Git -> Project from Git (with smart import) :

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/2.jpg)

Choose Clone URI and press next: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/3.jpg)

Paste the following in the URI section:  https://github.com/dianxiangxu/GPMS-NGAC.git

Also, put your Github login and password in Authentication and click next: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/4.jpg)

Leave only the "master" branch selected and press next: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/5.jpg)

Choose the directory or leave the default one and press next: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/6.jpg)

Click finish after the project is loaded: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/7.jpg)

The project structure should look like this: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/8.jpg)

Right click on the project -> Maven -> Update Project: 

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/10.jpg)

Choose the GPMS-NGAC and press ok:

![](https://github.com/dianxiangxu/GPMS-NGAC/blob/master/Documentation/InstallationScreenshots/ProjectImport/11.jpg)

The project is all ready (you still need to build it, I do it after the tomcat is installed)