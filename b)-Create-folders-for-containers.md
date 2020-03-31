### Create folders for containers  

`sudo mkdir -p -m 774 /home/docker/downloadbox/radarr`  
`sudo mkdir -p -m 774 /home/docker/movies`  

`sudo mkdir -p -m 777 /home/docker/downloadbox/sonarr`  
`sudo mkdir -p -m 774 /home/docker/tvseries`  

`sudo mkdir -p -m 774 /home/docker/downloadbox/jackett/blackhole`  

`sudo mkdir -p -m 774 /home/docker/downloadbox/deluge`  
`sudo mkdir -p -m 774 /home/docker/downloadbox/downloads/incomplete /home/docker/downloadbox/downloads/complete`  

`sudo mkdir -p -m 774 /home/docker/downloadbox/bazarr`  

`chown -R docker:docker /home/docker`  