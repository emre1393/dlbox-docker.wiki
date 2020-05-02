Basicly, we already have nginx container, get ssl cert with webroot challange and enable it in nginx.conf file.  

 
--SSL Init  

-Create a common ACME-challenge directory (for Let's Encrypt):  
`mkdir -p /var/www/_letsencrypt`  
`chown www-data /var/www/_letsencrypt`  


--Certbot procedure  

0. Install Certbot  
`sudo apt-get update`  
`sudo apt-get install software-properties-common`  
`sudo add-apt-repository universe`  
`sudo add-apt-repository ppa:certbot/certbot`  
`sudo apt-get update`  
`sudo apt-get install certbot`  

1.Obtain certificate (replace "yourdomain.com"):  

`sudo certbot certonly --webroot -d yourdomain.com --email info@yourdomain.com -w /var/www/_letsencrypt -n --agree-tos --force-renewal`  

2.Uncomment SSL related directives in configuration:  

`sed -i -r 's/#?;#//g' ./nginx/nginx.conf`  
  
5.Restart NGINX container:  
`docker restart nginx`  

6.Configure Certbot to reload NGINX after success renew:  

`echo -e '#!/bin/bash\ndocker restart nginx' | sudo tee /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  

`sudo chmod a+x /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  