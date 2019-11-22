I'm a dummy and struggle with docker a lot so these are some notes about docker and natlas.

## Natlas Server

### With elasticsearch on host
```
sudo docker run -d --env-file=.env --net=host --mount type=bind,src=/home/dade/natlas/natlas/natlas-server/tmp/dockerdata,dst=/data natlas-server
```

### With elasticsearch in another container
idk yet but I'll figure it out