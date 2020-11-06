# Welcome to the ThreatPursuit-VM wiki!

Check back here regularly as we are compiling a list of How-To and Known-Issues.


## Known Issues

### **Microsoft Windows 10 VirtualBox Issues with Docker**

Some users may experience issues with installation of Docker-Desktop whilst using Oracle Virtualbox as a virtualisation platform from a Microsoft Windows 10 Host.  Irrespective of whether you've enabled virtualisation or not, the virtual machine will not honour the configuration and cause generic failures running or launching docker. 

Docker is known to work with the following OS Configuration (With Virtualisation Counter Enabled)
* Microsoft Windows 10 Pro N, AMD Chipset, VMWare Workstation 14.x or greater
* VMWare Player 14.x or greater
* MacOSX Catalina 10.15.7 running VMware Fusion 11.5.3 or greater
* MacOSX Catalina 10.15.7 running Oracle VirtualBox 6.1.16 

## Installation and Logs ##

ThreatPursuit VM installation log are kept in the C:\ProgramData\chocolatey\logs\ directory. Within here you will find the installation summary and details of packages installed, aswell as any verbose error or warning messaging. 


