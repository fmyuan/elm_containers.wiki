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

Enter Command Line (PowerShell or WSL) as an Admin user like following,

```
PS C:\windows\system32>
```

Enter command (with known YOUR-USER-ID): 

```
net localgroup docker-users "YOUR-USER-ID" /ADD
```

OR, if under corporation domain (with known DOMAIN-NAME\YOUR-USER-ID, e.g. ORNL\???)

```
net localgroup docker-uers "DOMAIN-NAME/YOUR-USER-ID" /ADD
```

**(3) run docker-desktop**

BY click *docker desktop* app, docker engine will run in your windows.


BY click PowerShell (or WSL), enter Windows Command Line (as normal user). ```PS C:\Users\YOUR-USER-ID>```

```
PS C:\Users\YOUR-USER-ID>docker pull fmyuan2021/elmdockers2022:latest
```

After your successful docker pull image, it will show in your `docker desktop` app under `images`. 


In your `docker desktop` app, create a volume under ```Volumes```, e.g. 'VolELM'.




# II. (optional) docker build an image - for docker developer ONLY
```
$ docker build ~/mygithub/simulation_containers/docker/elm/release-v2.0.0 -t fmyuan2021/elmdockers2022:latest

```



# III. docker exec command - ELM docker runs

**NOTE:** prior to following steps, make a docker volume in your app, namely `VolELM` which will hold your data (?? to check)

## METHOD A: Enter inside container, AND, run the example.
```
$ docker run -t -i --hostname=docker --user=modeluser -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest

modeluser$docker:/$cd scripts/

modeluser$docker:/$bash OLMT_docker_example.sh

```

## METHOD B: Run the example without enter the container, AND, save the output in your explicitly-specified directory, `${PATH_TO_OUTPUT_IN_HOST}`, e.g. on Mac `$HOME/ngee_output`, OR, on Windows (by PowerShell) `C:/Users/$userid/ngee_output`

```
$ docker run -t -i --hostname=docker --user=modeluser -v ${PATH_TO_OUTPUT_IN_HOST}:/output -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest /bin/sh -c 'cd /scripts/ && bash OLMT_docker_example.sh'
```

# docker jupyterbook for data inspecting and analysis

