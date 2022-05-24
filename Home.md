ELM docker for NGEE-Arctic Project



# docker build an image
```
$ docker build ~/mygithub/simulation_containers/docker/elm/release-v2.0.0 -t fmyuan2021/elmdockers2022:latest

```

# docker exec command

## enter inside container, AND, run the example.
```
$ docker run -t -i --hostname=docker --user=modeluser -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest

modeluser$docker:/$cd scripts/

modeluser$docker:/$bash OLMT_docker_example.sh

```

## run the example without enter the container, AND, save the output in your explicitly-specified directory, `${PATH_TO_OUTPUT_IN_HOST}`

```
$ docker run -t -i --hostname=docker --user=modeluser -v ${PATH_TO_OUTPUT_IN_HOST}:/output -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest /bin/sh -c 'cd /scripts/ && bash OLMT_docker_example.sh'
```
