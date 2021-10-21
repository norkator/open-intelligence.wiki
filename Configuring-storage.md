This article goes trough fairly complicated process for configuring camera folders and mounting drives to gain access to `/output` folder where all your image data relies. Article expects that your storage is Windows machine with samba `cifs` share.

This article is written for Docker use case where whole application is running in Docker host, as example Ubuntu Server 20.04.

## Mounting drives

### Mount camera folders
...

### Mount storage for `/output`
* Output is main folder for Open-Intelligence to put all image data. 
* Recommended way is to have dedicated storage space somewhere which is possibly mirrored with RAID.

Docker host machine mount setup
1. `sudo mkdir /mnt/oi-output-mount`
2. `sudo mount -t cifs -o user=<your-user-account> //<storage-server-address>/output /mnt/oi-output-mount`


## Configurin `docker-compose.yml` with drives
...