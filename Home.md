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

**(3) run docker-desktop**

BY clicking *docker desktop* app in your desktop or task menu, docker engine will run in your windows.


BY clicking PowerShell (or WSL), enter Windows Command Line (as normal user), as following:

```
docker pull fmyuan2021/elmdockers2022:latest
```

After your successful docker pulling of image, it will show in your `docker desktop` app under `images`. 




# II. docker image pull from docker hub - ELM docker

The docker image is called ```fasstsimulation/elm-builds```, with tag ```elm_v2-for-ngee```. So the full name is ```fasstsimulation/elm-builds:elm_v2-for-ngee```, which will be used as an example in this wiki.

```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee

```



# III. docker exec command - ELM docker runs

## **STEP 1:** prior to following steps, make ```docker volumes``` in your Docker Desktop App.

Namely 2 docker volumes which will hold your I/O data, e.g. ```VolELM_inputs```, ```VolELM_runs```, by clicking Left pannel 'Volumes' and then upper-right 'Create(+)' button. It shall be like the following:

![Screen Shot 2022-06-06 at 2 49 52 PM](https://user-images.githubusercontent.com/1952960/172227262-daa19d14-9502-44a5-9ecd-209ffe83f003.png)


## **STEP 2:** Run docker with input data downloading script.

**NOTE:** It's only needed to download inputs into Docker Volumes ***ONCE***. Unless you purposely delete VolELM_inputs from Docker, it will be there.


```
docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ fasstsimulation/elm-builds:elm_v2-for-ngee /bin/sh -c 'cd /scripts/ && bash download_elm_singlesite_forcing_data.sh'
```

While downloading is running, you can brower data folder 'VolELM_inputs', in your Docker App.

![image](https://user-images.githubusercontent.com/1952960/172232510-6dc76cf5-4fa6-42a3-b342-34862734c16c.png)




## **STEP 3:** Run the example without enter the container, while saving data into Volumes.


```
docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ fasstsimulation/elm-builds:elm_v2-for-ngee /bin/sh -c 'cd /scripts/ && bash OLMT_docker_example.sh'
```

While model is running, you can brower data folders, in your Docker App.

![image](https://user-images.githubusercontent.com/1952960/172229967-46c2ba9a-83b7-441f-bab6-16da778bb972.png)

 


## **STEP 3.** Save the output in your explicitly-specified directory in your computer.

![image](https://user-images.githubusercontent.com/1952960/172233078-ff950fdd-feb8-4abb-aba2-2cfdf32ea926.png)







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