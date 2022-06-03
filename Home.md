ELM docker for NGEE-Arctic Project

# I. Install docker app

## on Mac OS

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

**(3) run docker-desktop**

BY clicking *docker desktop* app in your desktop or task menu, docker engine will run in your windows.


BY clicking PowerShell (or WSL), enter Windows Command Line (as normal user), as following:

```
docker pull fmyuan2021/elmdockers2022:latest
```

After your successful docker pulling of image, it will show in your `docker desktop` app under `images`. 




# II. (OPTIONAL) docker build an image - for docker developer ONLY
```
docker build ~/mygithub/simulation_containers/docker/elm/release-v2.0.0 -t fmyuan2021/elmdockers2022:latest

```



# III. docker exec command - ELM docker runs

**NOTE:** prior to following steps, make a docker volume in your app, namely `VolELM` which will hold your data (?? to check)

## METHOD A: Enter inside container, AND, run the example.
```
docker run -t -i --hostname=docker --user=modeluser -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest

cd scripts/

bash OLMT_docker_example.sh

```

## METHOD B: Run the example without enter the container, AND, save the output in your explicitly-specified directory, `${PATH_TO_OUTPUT_IN_HOST}`, e.g. on Mac `$HOME/ngee_elm_outputs`, OR, on Windows (by PowerShell) `C:/Users/$userid/ngee_output`

```
mkdir $HOME/ngee_elm_outputs
```

```
docker run -t -i --hostname=docker --user=modeluser -v ${HOME}/ngee_elm_outputs:/output fmyuan2021/elmdockers2022:latest /bin/sh -c 'cd /scripts/ && bash OLMT_docker_example.sh'
```

After running done (during model running), you can brower data folders (using finder on Mac or explorer on Windows) in above-created directory.







# IV. docker jupyterbook for ELM data inspecting and analysis

## pull `elmdatatools` docker image, as following:
```
docker pull fmyuan2021/elmdatatools2022:latest
```

## run `elmdatatools` docker, as following:

```
docker run -t -i -p 8888:8888 fmyuan2021/elmdatatools2022:latest
```

It will pop up message like following (**NOTE: the url link WILL BE different each time your run it**):
```
    To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-8-open.html
    Or copy and paste one of these URLs:
        http://ca6ee7d11373:8888/lab?token=ee42c116fc4ea42ca463ea2c96b17cdb13a03b533fa29a3b
     or http://127.0.0.1:8888/lab?token=ee42c116fc4ea42ca463ea2c96b17cdb13a03b533fa29a3b

```

THEN, copy and paste one of 2 URLS in your internet browser, as shown in last 2 lines (DON'T copy 'or', just those starting with http://).

## ELM data inspecting (monitoring) during model running

(in progress ...)


## ELM data analysis after running

(in progress ...)