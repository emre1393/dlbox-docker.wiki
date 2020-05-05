Basicly, we already have nginx container, get ssl cert with webroot challange and enable it in nginx.conf file.  

 
--Certbot procedure  

0. Install Certbot  
`sudo apt-get update`  
`sudo apt-get install software-properties-common`  
`sudo add-apt-repository universe`  
`sudo add-apt-repository ppa:certbot/certbot -y`  
`sudo apt-get update`  
`sudo apt-get install certbot`  

1.Obtain certificate (replace "yourdomain.com"):  

`sudo certbot certonly --webroot -d yourdomain.com --email info@yourdomain.com -w /home/docker/dlbox/nginx/certbot -n --agree-tos --force-renewal`  

2.Uncomment SSL related directives in configuration:  

`sed -i -r 's/#?;#//g' ./nginx/nginx.conf`  
  
3.Restart NGINX container:  
`docker restart nginx`  

4.Configure Certbot to reload NGINX after success renew:  

`echo -e '#!/bin/bash\ndocker restart nginx' | sudo tee /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  

`sudo chmod a+x /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  