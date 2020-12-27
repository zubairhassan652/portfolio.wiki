# **Supervisor Configration**

add supervisor config content to  at /etc/supervisor/conf.d/portfolio_web.conf

```
[program:web]
directory=/home/zubairhassan652/portfolio
command=/home/zubairhassan652/portfolio/venv/bin/gunicorn --workers 1 --bind unix:/home/zubairhassan652/portfolio/portfolio_web.sock portfolio.wsgi:application
user=zubairhassan652
group=www-data
autostart=true
autorestart=true
stderr_logfile=/var/log/gunicorn/portfolio_web.err.log
stdout_logfile=/var/log/gunicorn/portfolio_web.out.log

[group:zubairhassan652]
programs:web
```
 
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl status

ls -la


# **Django Configuration**

```
server {
   listen       80;
   server_name 140.82.45.79;
    location /static/ { 
	autoindex off;
        alias /home/zubairhassan652/portfolio/static; 
    } 
    location / { 
         proxy_pass_request_headers on;
                proxy_set_header        X-Real-IP $remote_addr;
                proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header        Host $http_host;
                proxy_redirect          off;
        proxy_pass http://unix:/home/zubairhassan652/portfolio/portfolio_web.sock; 
	 proxy_set_header        X-Forwarded-Proto $scheme;
    } 
}
```

# **React Configration**

```
server {
  root /home/zubairhassan652/portfolio/build;
  index index.html;
  server_name zubairhassan.site;
  location / {
    try_files $uri $uri/ /index.html;
  }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/zubairhassan.site/fullchain.pem; # ma$
    ssl_certificate_key /etc/letsencrypt/live/zubairhassan.site/privkey.pem; # $
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = zubairhassan.site) {
        return 301 https://$host$request_uri;
    } # managed by Certbot
```
    		
===========================================================
# Linux/Ubuntu command to start from scratch

```
sudo apt update
sudo apt install nginx -y
sudo apt install git -y
sudo apt install supervisor -y
sudo apt-get install gunicorn -y
sudo apt-get install python3-venv -y
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install nodejs
mkdir portfolio
cd portfolio
git clone https://github.com/zubairhassan652/portfolio.git .
python3 -m venv venv
cd frontend  
npm install --no-optional
npm run build
```

# Install SSL certificate to nginx for serving https traffic

```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx
sudo certbot --nginx
```


# Enable firewall rules for listing on a server

```
sudo ufw status  // it will say our firewall is inactive
sudo ufw enable  // it will enable our firewall
sudo ufw app list // it will list the apps
``` 

If we check the status now it will be active But if we want to access our application we won't be able to do it because the firewall will block us. To allow access we need to run the following command(s).

```
sudo ufw allow 'Nginx HTTP'  // to allow http only (enough for now)
sudo ufw allow 'Nginx HTTPS'  // to allow https 
sudo ufw allow 'Nginx Full'  // to allow full nginx
```