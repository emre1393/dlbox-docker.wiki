### Add and enable/start systemd services  

#### Radarr  

`sudo wget https://github.com/emre1393/downloadbox-systemd/raw/master/docker-radarr.service -O /etc/systemd/system/docker-radarr.service`  

--Set permissions  
`sudo chmod 644 /etc/systemd/system/docker-radarr.service`  
--restart systemd  
`systemctl daemon-reload`  
--Enable and Start  
`sudo systemctl enable docker-radarr`  
`sudo systemctl start docker-radarr`  
--Check Status:  
`sudo systemctl status docker-radarr`  
--stop  
`sudo systemctl stop docker-radarr`  
--web interface is "http://ip:7878"  


#### Sonarr  

`sudo wget https://github.com/emre1393/downloadbox-systemd/raw/master/docker-sonarr.service -O /etc/systemd/system/docker-sonarr.service`  

--Set permissions  
`sudo chmod 644 /etc/systemd/system/docker-sonarr.service`  
--restart systemd  
`systemctl daemon-reload`  
--Enable and Start  
`sudo systemctl enable docker-sonarr`  
`sudo systemctl start docker-sonarr`  
--Check Status:  
`sudo systemctl status docker-sonarr`  
--stop  
`sudo systemctl stop docker-radarr`  
--web interface is "http://ip:8989"  


#### Jackett  

`sudo wget https://github.com/emre1393/downloadbox-systemd/raw/master/docker-jackett.service -O /etc/systemd/system/docker-jackett.service`  

--Set permissions  
`sudo chmod 644 /etc/systemd/system/docker-jackett.service`  
--restart systemd  
`systemctl daemon-reload`  
--Enable and Start  
`sudo systemctl enable docker-jackett`  
`sudo systemctl start docker-jackett`  
--Check Status:  
`sudo systemctl status docker-jackett`  
--stop  
`sudo systemctl stop docker-jackett`  
--web interface is "http://ip:9117"  


#### Deluge  

`sudo wget https://github.com/emre1393/downloadbox-systemd/raw/master/docker-deluge.service -O /etc/systemd/system/docker-deluge.service`  

--Set permissions  
`sudo chmod 644 /etc/systemd/system/docker-deluge.service`  
--restart systemd  
`systemctl daemon-reload`  
--Enable and Start  
`sudo systemctl enable docker-deluge`  
`sudo systemctl start docker-deluge`  
--Check Status:  
`sudo systemctl status docker-deluge`  
--stop  
`sudo systemctl stop docker-deluge`  
--web interface is "http://ip:8112"  


#### Bazarr  

`sudo wget https://github.com/emre1393/downloadbox-systemd/raw/master/docker-bazarr.service -O /etc/systemd/system/docker-bazarr.service`  

--Set permissions  
`sudo chmod 644 /etc/systemd/system/docker-bazarr.service`  
--restart systemd  
`systemctl daemon-reload`  
--Enable and Start  
`sudo systemctl enable docker-bazarr`  
`sudo systemctl start docker-bazarr`  
--Check Status:  
`sudo systemctl status docker-bazarr`  
--stop  
`sudo systemctl stop docker-bazarr`  
--web interface is "http://ip:6767"  