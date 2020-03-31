## Configure apps for reverse proxy  

Radarr, Sonarr and Jackett needs "URL Base" modification to work with reverse proxy. Deluge doesn't need this.  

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
