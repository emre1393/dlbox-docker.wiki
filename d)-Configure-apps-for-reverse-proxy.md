## Configure apps for reverse proxy  

Radarr, Sonarr and Jackett needs "URL Base" modification to work with reverse proxy. Deluge doesn't need this.  

First, i have set bind address as localhost by default,  
to access web ui of containers, you need to replace 127.0.0.1 with 0.0.0.0 in yml file.  
then re-deploy docker compose, do these url changes in these apps.  
then revert yml file changes and re-deploy docker compose again.  

#### Radarr  
* Add "/radarr" and restart radarr  

![radarr reverse proxy config-1](https://i.imgur.com/24mnmsP.png)
![radarr reverse proxy config-2](https://i.imgur.com/Mbt3hTe.png)

---------------------------------------------------------------------------------------------------------
#### Sonarr
* Add "/sonarr" and restart sonarr  

![sonarr reverse proxy config-1](https://i.imgur.com/0YI8V7r.png)
![sonarr reverse proxy config-2](https://i.imgur.com/en2DGGP.png)

---------------------------------------------------------------------------------------------------------
#### Jackett
* Add "/jackett" and restart jackett  

![jackett reverse proxy config-1](https://i.imgur.com/vjOdRgD.png)

---------------------------------------------------------------------------------------------------------
#### Bazarr
* Add "/bazarr/" and restart bazarr  

![bazarr reverse proxy config-1](https://i.imgur.com/LncZgOJ.png)
![bazarr reverse proxy config-2](https://i.imgur.com/Vw6cKLL.png)

