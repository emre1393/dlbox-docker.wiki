## Install Docker, Docker-compose

`sudo apt-get install docker docker-compose`  

## Download yml file and fire up containers

`mkdir dlbox`  
`cd dlbox`  
`wget https://github.com/emre1393/dlbox-docker/raw/master/docker-compose.yml -O ./docker-compose.yml`  
`docker-compose up -d`  

#### Radarr web interface is "http://ip:7878"  
#### Sonarr web interface is "http://ip:8989"  
#### Jackett web interface is "http://ip:9117"  
#### Deluge web interface is "http://ip:8112"  
#### Bazarr web interface is "http://ip:6767"  
#### Plex web interface is "http://ip:32400/web"  