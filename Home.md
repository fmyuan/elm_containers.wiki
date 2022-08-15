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

NOTE: assuming you've already installed Docker and its Desktop App.

## **STEP 1. Download** Docker image of 'fasst_simulation_tools'
Open terminal, and type the following:
```
docker pull fmyuan2021/fasst_simulation_tools:latest
```


## STEP 2. Open Docker Desktop, if installed, and create a Volume for a work directory to save your results.

### Suppose that had already run ELM, and saved all outputs in a docker Volume on disk, named ```VolELM_outputs```, like:
 
<img width="1106" alt="Screen Shot 2022-08-15 at 10 32 19 AM" src="https://user-images.githubusercontent.com/1952960/184655945-87727777-51f4-4171-b1de-cd7cb671889a.png">


### Click to open 'VolELM_outputs', and then click UPPER/LEFT Tab ```DATA```, under which ELM output directories will show like following, if unfolded:
<img width="1103" alt="Screen Shot 2022-08-15 at 10 43 08 AM" src="https://user-images.githubusercontent.com/1952960/184657201-67957825-5ae8-4bfd-8706-014d38fede31.png">

**NOTE:** the slightly-whiten file ```ELM_output.nc``` is that merged all outputs,and will be for visualizing.

### NOW, click the most LEFT/UPPER```Volumes``` to back to Volumes panel, and click its UPPER/RIGHT button ```Create+``` to create a new volume, named as 'VolELM_work', which will be used to store your analysis results.
 
<img width="1106" alt="Screen Shot 2022-08-15 at 10 55 41 AM" src="https://user-images.githubusercontent.com/1952960/184659666-d11f9ec4-ca3d-4fa2-9007-19a7c813bb0d.png">

**AND,** you then should see the following:
<img width="1098" alt="Screen Shot 2022-08-15 at 10 55 59 AM" src="https://user-images.githubusercontent.com/1952960/184659926-eb9962b8-4482-4a21-a125-a699d8c57bf8.png">





## STEP 3. Launch/run docker 'fasst_simuation_tools' 

**In Terminal**, type the following command:
```
docker run -t -i -v VolELM_outputs:/home/jovyan/output/ -v VolELM_work:/home/jovyan/work -p 8888:8888 fmyuan2021/fasst_simulation_tools:latest
```

**if successful**, the following message will show in your terminal window,

<img width="781" alt="Screen Shot 2022-08-15 at 11 10 36 AM" src="https://user-images.githubusercontent.com/1952960/184662177-323485a0-62ac-44ba-a31b-199bfb813699.png">


**AS hinted, do one of 3 methods, to lanuch jupyter notebook, in YOUR internet browser. The following will be showing, maybe slightly different in yours. AND thereforward you're going to do visiualization in this browser windows.

![Screen Shot 2022-08-15 at 11 25 39 AM](https://user-images.githubusercontent.com/1952960/184664973-a49114d5-6098-4d83-90d1-1360d9ae0b4a.png)

**NOTE that:** 2 blue-highlighted files, which are two main scripts to be run in this example.


## STEP 4 - Example A. Make 2 example Figures of publish-quality from ELM outputs.

### (1) click-open the script file, `run_plot_KG64)ELM_output.ipynb`, it shall be showing:

![Screen Shot 2022-08-15 at 11 39 07 AM](https://user-images.githubusercontent.com/1952960/184668708-65e1aaee-86a6-4460-b1f6-34771c924fdf.png)

NOTE: in the above screen-shot, there are 4 click-buttons highlighted in a yellow circle. Those 4 buttons are for running jupyter notebook scripts - if your mouse pointer hover on each one, it will show what would happen when click. 

### (2) For an example, if click that fast-forward-like button, it will run script in all-steps (blocks of scripts indiced in [], called cells in ipynb) at once. 
![Screen Shot 2022-08-15 at 11 53 00 AM](https://user-images.githubusercontent.com/1952960/184670980-19295de1-f382-4f1a-89b6-3479dc3e5a22.png)


And after successfully running script, it will show like following in this example.

![Screen Shot 2022-08-15 at 12 07 35 PM](https://user-images.githubusercontent.com/1952960/184672565-5eff1f1b-9d6f-4fc3-915a-4785ed04ef5d.png)

**NOTE:** You can check if there are 2 images of Figures generated from this script, in Docker Desktop App's VolELM_work directory, AND save them to your local file system if want to. 
<img width="1102" alt="Screen Shot 2022-08-15 at 12 13 49 PM" src="https://user-images.githubusercontent.com/1952960/184673451-971228f7-e694-4711-8e73-0d735b5bc399.png">

