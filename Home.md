ELM docker for NGEE-Arctic Project



# docker build an image
```
$ docker build ~/mygithub/simulation_containers/docker/elm/release-v2.0.0 -t fmyuan2021/elmdockers2022:latest

```

# docker exec command
```
# docker run -t -i --hostname=docker --user=modeluser -v VolELM:/etc/VolELM fmyuan2021/elmdockers2022:latest
```

