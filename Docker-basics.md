Basic commands and things needed with development or running Open-Intelligence.

... todo...

### Run compose yml file
`docker-compose up`
Will build and start all defined containers in configuration.


### List running containers
`sudo docker ps`


### Run command in container from host
```shell script
sudo docker exec -it 260635d3e66a ls
```
* `ls` = command to run
* `260635d3e66a` = container id


### Run as daemon (service)
`sudo docker-compose up -d`
* `-d` is daemon flag. 