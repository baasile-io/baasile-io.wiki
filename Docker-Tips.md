## Stop / remove all containers

```shell
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```

## Remove all images

```shell
docker rmi $(docker images -q)
```

## Error: Port is already allocated

```shell
sudo lsof -i :PORT  # get PID
sudo kill -9 PID
```