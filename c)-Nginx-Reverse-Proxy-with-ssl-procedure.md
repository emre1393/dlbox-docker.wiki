Basicly, install nginx from ubuntu repo, put nginx.conf file, get ssl cert with webroot challange.  

--Install nginx  
`sudo apt-get install nginx`  

--delete default site entries  
`rm /etc/nginx/sites-available/default`  
`rm /etc/nginx/sites-enabled/default`  

--Copy Nginx configuration file to /etc/nginx folder  
-Open it and replace "yourdomain.com" with your domain name.  
`wget https://github.com/emre1393/dlbox-docker/raw/master/nginx.conf`  
`sed -i 's|yourdomain.com|YOURREALDOMAINHERE|g' ./nginx.conf`  
`sudo cp nginx.conf /etc/nginx/nginx.conf`  
`wget https://ssl-config.mozilla.org/ffdhe4096.txt -O /etc/nginx/dhparam`  
 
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

1.Comment out SSL related directives in configuration:  

`sed -i -r 's/(listen .*443)/\1;#/g; s/(ssl_(certificate|certificate_key|trusted_certificate) )/#;#\1/g' /etc/nginx/nginx.conf`  

2.Reload NGINX:  

`sudo nginx -t && sudo systemctl reload nginx`  

3.Obtain certificate (replace "yourdomain.com"):  

`sudo certbot certonly --webroot -d yourdomain.com --email info@yourdomain.com -w /var/www/_letsencrypt -n --agree-tos --force-renewal`  

4.Uncomment SSL related directives in configuration:  

`sed -i -r 's/#?;#//g' /etc/nginx/nginx.conf`  
  
5.Reload NGINX:  
`sudo nginx -t && sudo systemctl reload nginx`  

6.Configure Certbot to reload NGINX after success renew:  

`echo -e '#!/bin/bash\nnginx -t && systemctl reload nginx' | sudo tee /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  

`sudo chmod a+x /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh`  