### Add docker user  
You can use another username, mine is "docker".  

`adduser --system --shell /bin/false --group --disabled-login docker`  
`usermod -u 1000 docker`  
`groupmod -g 1000 docker`  