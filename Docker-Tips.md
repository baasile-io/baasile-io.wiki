## Stop / remove all Docker containers

```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```

## Error: Port is already allocated

```
sudo lsof -i :PORT
sudo kill -9 PORT
```