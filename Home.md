ELM docker for NGEE-Arctic Project

# I. Install docker app

## on Mac OS

## on Windows OS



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

