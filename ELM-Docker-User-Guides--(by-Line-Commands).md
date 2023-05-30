# I. Create a Docker of ELM Model

## STEP 1. Create or copy a docker file for ELM Model.

Here, as an example, git clone a repository, in which a few `Dockerfile` are well-tested.
```
git clone https://github.com/fmyuan/elm_containers.git```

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
docker buildx build --push -t yuanfornl/elm_containers2022:latest --no-cache --platform linux/amd64 -f ./Dockerfile
```

# II. ELM Docker Usages

## docker pull

## docker run

## docker edit (save)