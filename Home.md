ELM docker for NGEE-Arctic Project

# I. Install docker app

## on Mac OS
**Installation guide:**
Please see [Instructions for Mac](https://docs.docker.com/desktop/mac/install/).

NOTE: when downloading, there are TWO versions for Mac, either with Intel Chip or Mac Chip (mostly newer machine)


## on Windows OS

**(1) Installation guide:**
[Instructions for Windows](https://docs.docker.com/desktop/windows/install/#install-docker-desktop-on-windows)

Windows Installer: [docker installer](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)

*TIPS*: Must be an admin user to install it. 

IF WSL activiated, maybe chose it when asked. IF don't know what WSL is, click PowerShell is enough (and when asked during installation, don't chose WSL).

For ornl users, please run installer by pre-generating a temporary ./ornl_admin (using self-elevation tool in your system). This will also be used for step (2) below.

**(2) Add your-user-id into 'docker-users' group**

Enter Command Line (PowerShell) as an Admin user, so that you will have a terminal like following,```
PS C:\windows\system32>```. Go to windows task menu, look for PowerShell, and right click it and chose run as administrator.

Then, Enter a command, with ***YOUR-USER-ID*** exactly as your login user name into your local system, for an example, ```f9y``` : 

```
net localgroup docker-users "YOUR-USER-ID" /ADD
```

***OR***, if under corporation domain (with known DOMAIN-NAME\YOUR-USER-ID, e.g. ```ORNL\f9y```)

```
net localgroup docker-uers "DOMAIN-NAME/YOUR-USER-ID" /ADD
```



<br>
<br>
<br>



# II. ELM docker usages 

## by Docker Desktop App


## by Docker line commands


