# Nginx.conf
The Nginx configuration is a file that defines how the Nginx web server handles HTTP traffic. This file includes a number of parameters that define server behavior, such as the user that owns and runs the Nginx server, the number of worker processes, the location of the error log, and more.

Here is an example of an nginx.conf file:
```# Define the user that will own and run the Nginx server
user  nginx;

# Define the number of worker processes; recommended value is the number of
# cores that are being used by your server
worker_processes  1;

# Define the location on the file system of the error log, plus the minimum
# severity to log messages for
error_log  /var/log/nginx/error.log warn;

# Define the file that will store the process ID of the main NGINX process
pid        /var/run/nginx.pid;

# events block defines the parameters that affect connection processing.
events {
    # Define the maximum number of simultaneous connections that can be opened by a worker process
    worker_connections  1024;
}

# http block defines the parameters for how NGINX should handle HTTP web traffic
http {
    # Include the file defining the list of file types that are supported by NGINX
    include       /etc/nginx/mime.types;

    # Define the default file type that is returned to the user
    default_type  text/html;

    # Define the format of log messages.
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    # Define the location of the log of access attempts to NGINX
    access_log  /var/log/nginx/access.log  main;

    # Define the parameters to optimize the delivery of static content
    sendfile        on;
    tcp_nopush     on;
    tcp_nodelay    on;

    # Define the timeout value for keep-alive connections with the client
    keepalive_timeout  65;

    # Define the usage of the gzip compression algorithm to reduce the amount of data to transmit
    #gzip  on;

    # Include additional parameters for virtual host(s)/server(s)
    include /etc/nginx/conf.d/*.conf;

    upstream app_servers {
        server 192.168.1.245:8000; #Replace with your App WSGI server's address.
    }
}
```

This version is more optimized for a k3s cluster, but it's virtually the same, save for the upstream app_server.

# Project Configuration
The project configuration file defines how Nginx handles traffic for the project. It includes a number of parameters that define server behavior, such as the server name, the SSL certificate and key, the proxy server location, and more.

Here is an example of a project.conf file:
server {
    listen 80;
    server_name sailorsdailyjill.social www.sailorsdailyjill.social;
    return 301 https://$host$request_uri;
}
server{
    listen 443 ssl;
    server_name sailorsdailyjill.social www.sailorsdailyjill.social;
    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }
    ssl_certificate /etc/nginx/ssl/certs/www.sailorsdailyjill.social.crt;
    ssl_certificate_key /etc/nginx/ssl/private/www.sailorsdailyjill.social-ca.key;
    ssl_trusted_certificate /etc/nginx/ssl/certs/www.sailorsdailyjill.social-ca.pem;
    
    location / {
        proxy_pass http://app_servers;
    
        # Do not change this
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-CSRFToken $http_x_csrf_token;
    }


    location /static {
        alias /app/static/;
        expires 1d;
        add_header Cache-Control "public, max-age=86400, immutable";
    }
}
```
