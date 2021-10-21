Basic commands and things needed with development or running Open-Intelligence.

... todo...

### Run compose yml file
```shell script
sudo docker-compose up
```
Will build and start all defined containers in configuration.


### List running containers
```shell script
sudo docker ps
```


### Run command in container from host
```shell script
sudo docker exec -it 260635d3e66a ls
```
* `ls` = command to run
* `260635d3e66a` = container id


### Run as daemon (service)
```shell script
sudo docker-compose up -d
```
* `-d` is daemon flag. 


## Show container logs
```shell script
sudo docker logs ba2ce6a9a90d
```
`ba2ce6a9a90d` = container id, get your id with `sudo docker ps`