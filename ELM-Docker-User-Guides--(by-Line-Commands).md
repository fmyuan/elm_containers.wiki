# I. Create a Docker of ELM Model

## STEP 1. Create or copy a docker file for ELM Model.

Here, as an example, git clone a repository, in which a few `Dockerfile`s are well-tested, and by default Docker engine will use 'Dockerfile' in current directory. 
```
git clone https://github.com/fmyuan/elm_containers.git

cd ./elm_containers/docker/elm/elm_v2-for-ngee

(AND, `Dockerfile` is what to be used in this example)

```

## STEP 2. Build a docker

If it's a new system for docker, the very first step is to create a builder instance which only needed to do ONCE, such as
```
docker buildx create --name multibuilder --use
```

THEN, build the docker, as following:
```
docker buildx build --push -t yuanfornl/elm_containers2022:latest --no-cache --platform linux/amd64 ./
(NOTE here, docker build will use default file 'Dockerfile' in current directory. And the full command is like: 
docker buildx build --push -t yuanfornl/elm_containers2022:latest --no-cache --platform linux/amd64 -f ./Dockerfile . )
```

# II. ELM Docker Usages

## docker pull
```
docker pull -t yuanfornl/elm_continers2022:latest
```

## (Optional) docker volumes
Make TWO (2) docker spaces for model inputs/outputs. Look this step is OPTIONAL, but it's better for data organization.
```
docker volume create VolELM_inputs
docker volume create VolELM_runs
docker volume ls
(this command will show just created 2 spaces within docker)
```
NOTE: It's only needed to download inputs into Docker Volumes ONCE. Unless you purposely delete VolELM_inputs from Docker, it will be there.


## docker run

The following command(s) will start an instance of pulled docker image, called `container`

### Accessing docker and run ELM like in a linux system
```
docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ yuanfornl/elm_docker2022:latest
```

NOTE: if open another linux terminal in your machine, and run the following command,
```
docker container ls
```

It will show current running container, with ID, IMAGE, STATUS, etc. info. That ID is very important for operative work with docker.


### run ELM docker commands
* Download inputs
```
docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ yuanfornl/elm_docker2022:latest /bin/sh -c 'cd /scripts/ && bash download_elm_singlesite_forcing_data.sh'
```
* Run ELM by implementing a bash script
```
docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ yuanfornl/elm_docker2022:latest /bin/sh -c 'cd /scripts/ && bash OLMT_docker_example.sh'
```

## ELM docker edits & save

* `docker container ls`

* `docker container commit`

* `docker cp`

* `docker push`
