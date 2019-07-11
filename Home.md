# Welcome to the MH2_test wiki!

## Running Microbiome Helper from Docker Image

### From the docker image source directory...Build the docker image
`docker build --tag=microbiomehelper .`

### Login to DockerHub
`docker login --username dockerdkd`

### Check the image built
`docker images`

### Tag the built image
`docker tag 635c2e5ce613 dockerdkd/microbiomehelper:latest`

### Push to DockerHUb
`docker push dockerdkd/microbiomehelper:latest`

### Run the Microbiome Helper Docker image
`docker run -it microbiomehelper:latest`

## === Tip to change the docker installation directory (where it stores the generated image) from the default / ===
We will use systemd from Ubuntu to control Docker behaviour

### Create a docker.service.d folder in /etc/systemd                
`sudo mkdir -p /etc/systemd/system/docker.service.d`

### Create a config file for controlling Docker; Open a new file in an editor such as nano
`sudo nano /etc/systemd/system/docker.service.d/docker-storage.conf`

### paste the following lines in the docker-storage.conf file using an editor (E.g nano)
``` 
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// --data-root="/path/to/new/docker_storage folder"
```
### REstart the docker service
`sudo systemctl daemon-reload`
`sudo systemctl restart docker`

### Check the change in directory by doing the following: It should now point to "/path/to/new/docker_storage folder"  
`docker info|grep -P "Docker Root Dir"`


##  === Tip to run docker without sudo everytime ===
### Add a user group docker
`sudo groupadd docker`
### Add the current user to this group
`sudo gpasswd -a $USER docker`
### Change to the new group; You can also logout and login again
`newgrp docker`

## Copy data files into the Microbiome Helper container

### Run the Microbiome Helper Docker image
`docker run -it microbiomehelper:latest`

### Get the container ID of the container that was run when you ran the image in the above command
`docker container ls -a`

### Copy the file in 
`docker cp ~/Downloads/mgs_tutorial_Oct2017.zip 2fba20b97125:/home/microbiomeuser`
### Restart the container and re-run the container as root; You need to do this once to change the permissions of the files copied into the container
`docker restart 2fba20b97125`

`docker exec --user root -it 2fba20b97125 bash`

### Now restart the container without root (with the --user microbiomeuser) to start running the workflow commands
`docker exec --user microbiomeuser -it 2fba20b97125 bash`


