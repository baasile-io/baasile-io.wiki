## Stop / remove all containers

```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```

## Remove all images

```
docker rmi $(docker images -q)
```

## Error: Port is already allocated

```
sudo lsof -i :PORT
sudo kill -9 PORT
```