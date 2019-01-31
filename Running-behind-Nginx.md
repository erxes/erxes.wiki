# erxes - domain settings + SSL
In all scenario, you have to edit your environment variables (.env file if you've cloned manually) to change domain settings. Let's say we're going to run erxes on `erxes.mydomain.com`.

(Change localhost to erxes.mydomain.com)
```YAML
erxes:
    image: erxes/erxes:docker-latest
    container_name: erxes
    environment:
      REACT_APP_CDN_HOST: http://erxes.mydomain.com/widgets 
      REACT_APP_CDN_HOST_API: http://erxes.mydomain.com/widgets-api
      REACT_APP_API_URL: http://erxes.mydomain.com/api
      REACT_APP_API_SUBSCRIPTION_URL: ws://erxes.mydomain.com/api/subscriptions
      NGINX_HOST: erxes.mydomain.com
    ports:
      - "3000:80"
    networks:
      - erxes-net
```
etc, change all erxes component's environment variables like this.
If you've setup SSL on your Nginx, then environment variables would be:
```YAML
erxes:
    image: erxes/erxes:docker-latest
    container_name: erxes
    environment:
      REACT_APP_CDN_HOST: https://erxes.mydomain.com/widgets 
      REACT_APP_CDN_HOST_API: https://erxes.mydomain.com/widgets-api
      REACT_APP_API_URL: https://erxes.mydomain.com/api
      REACT_APP_API_SUBSCRIPTION_URL: wss://erxes.mydomain.com/api/subscriptions
      NGINX_HOST: erxes.mydomain.com
    ports:
      - "3000:80"
    networks:
      - erxes-net
```



## Option 1 - Running erxes modules on 4 subdomain


**Option 1A:** If you've installed erxes app on your machine locally, Most basic Nginx configuration would be

```nginx
# erxes , we'll serve React files directly from Nginx.
server {
    server_name erxes.domain.com;
    listen 80;
    root /path/to/erxes.io/erxes/build;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}

# erxes-widgets-api , assuming it's running on 3100 port.
server {
    server_name erxes-widgets-api.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# erxes-widgets , assuming it's running on 3200 port.
server {
    server_name erxes-widgets.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3200;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# erxes-api , assuming it's running on 3300 port.
server {
    server_name erxes-api.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3300;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Option 1B:** If you're running erxes app using docker, Most basic Nginx configuration would be

```nginx
# erxes , assuming it's running on 3000 port.
server {
    server_name erxes.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# erxes-widgets-api , assuming it's running on 3100 port.
server {
    server_name erxes-widgets-api.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# erxes-widgets , assuming it's running on 3200 port.
server {
    server_name erxes-widgets.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3200;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# erxes-api , assuming it's running on 3300 port.
server {
    server_name erxes-api.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3300;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx logging format example:

```
log_format specialLog '$remote_addr forwarded for $http_x_real_ip - $remote_user [$time_local]  '
                          '"$request" $status $body_bytes_sent '
                          '"$http_referer" "$http_user_agent"';
```

Example `nginx.conf` example:

```nginx
user  nginx;
worker_processes  auto;
worker_rlimit_nofile 100000;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections 10240;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    default_type application/octet-stream;

    access_log off;

    # Headers
    add_header Strict-Transport-Security "max-age=7776000; preload";
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-XSS-Protection "1; mode=block";

    # Buffers
    client_body_buffer_size  128k;
    client_header_buffer_size 256k;
    client_max_body_size 8m;
    large_client_header_buffers 4 256k;

    # Timeouts
    client_body_timeout 12;
    client_header_timeout 12;
    keepalive_timeout 15;
    send_timeout 10;

    keepalive_requests 100000;
    reset_timedout_connection on;
    sendfile on;
    server_tokens off;
    tcp_nodelay on;
    tcp_nopush on;

    # Gzip
    gzip on;
    gzip_vary on;
    gzip_buffers 16 8k;
    gzip_comp_level 4;
    gzip_disable "msie6";
    gzip_http_version 1.1;
    gzip_min_length 256;
    gzip_proxied any;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript application/atom+xml application/ld+json application/manifest+json application/rss+xml application/vnd.geo+json application/vnd.ms-fontobject application/x-font-ttf application/x-web-app-manifest+json application/xhtml+xml font/opentype image/bmp image/svg+xml image/x-icon text/cache-manifest text/vcard text/vnd.rim.location.xloc text/vtt text/x-component text/x-cross-domain-policy font/truetype application/x-javascript;
}
```

_Make sure your docker containers are listening only on localhost. By default it will expose on all interface which is not recommended. Example:_
```Yaml
version: "3"
services:
  erxes:
    image: erxes/erxes:develop-latest
    container_name: erxes
    environment:
      REACT_APP_CDN_HOST: http://localhost:3200
      REACT_APP_API_URL: http://localhost:3300
      REACT_APP_API_SUBSCRIPTION_URL: ws://localhost:3300/subscriptions
      NGINX_HOST: localhost
    ports:
      - "127.0.0.1:3000:80"
    networks:
      - erxes-net
```

## Option 2 - Running erxes components on 1 domain

**Option 2A:** If you've installed erxes app on your machine locally, Most basic Nginx configuration would be

```nginx
server {
        listen 80;
        server_name erxes.domain.com;
        root /path/to/erxes/build;
        index index.html;
        error_log /var/log/nginx/erxes.error.log;

        location / {
                try_files $uri /index.html;
        }

        location /widgets-api/ {
                proxy_pass http://127.0.0.1:3100/;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location /api/ {
                proxy_pass http://127.0.0.1:3300/;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "Upgrade";
        }

        location /widgets/ {
                proxy_pass http://127.0.0.1:3200/;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
}
```

**Option 2B:** If you're running erxes app using docker, Most basic Nginx configuration would be

```nginx
# erxes , assuming it's running on 3000 port.
server {
    server_name erxes.domain.com;
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

# erxes-widgets-api , assuming it's running on 3100 port.

    location /widgets-api/ {
        proxy_pass http://127.0.0.1:3100/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

# erxes-widgets , assuming it's running on 3200 port.

    location /widgets/ {
        proxy_pass http://127.0.0.1:3200/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

# erxes-api , assuming it's running on 3300 port.

    location /api/ {
        proxy_pass http://127.0.0.1:3300/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $http_host;
        proxy_cache_bypass $http_upgrade;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx logging format example:

```
log_format specialLog '$remote_addr forwarded for $http_x_real_ip - $remote_user [$time_local]  '
                          '"$request" $status $body_bytes_sent '
                          '"$http_referer" "$http_user_agent"';
```

Example `nginx.conf` example:

```nginx
user  nginx;
worker_processes  auto;
worker_rlimit_nofile 100000;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections 10240;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    default_type application/octet-stream;

    access_log off;

    # Headers
    add_header Strict-Transport-Security "max-age=7776000; preload";
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-XSS-Protection "1; mode=block";

    # Buffers
    client_body_buffer_size  128k;
    client_header_buffer_size 256k;
    client_max_body_size 8m;
    large_client_header_buffers 4 256k;

    # Timeouts
    client_body_timeout 12;
    client_header_timeout 12;
    keepalive_timeout 15;
    send_timeout 10;

    keepalive_requests 100000;
    reset_timedout_connection on;
    sendfile on;
    server_tokens off;
    tcp_nodelay on;
    tcp_nopush on;

    # Gzip
    gzip on;
    gzip_vary on;
    gzip_buffers 16 8k;
    gzip_comp_level 4;
    gzip_disable "msie6";
    gzip_http_version 1.1;
    gzip_min_length 256;
    gzip_proxied any;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript application/atom+xml application/ld+json application/manifest+json application/rss+xml application/vnd.geo+json application/vnd.ms-fontobject application/x-font-ttf application/x-web-app-manifest+json application/xhtml+xml font/opentype image/bmp image/svg+xml image/x-icon text/cache-manifest text/vcard text/vnd.rim.location.xloc text/vtt text/x-component text/x-cross-domain-policy font/truetype application/x-javascript;
}
```

_Make sure your docker containers are listening only on localhost. By default it will expose on all interface which is not recommended. Example:_
```Yaml
version: "3"
services:
  erxes:
    image: erxes/erxes:develop-latest
    container_name: erxes
    environment:
      REACT_APP_CDN_HOST: http://erxes.domain.com/widgets
      REACT_APP_API_URL: http://erxes.domain.com/api
      REACT_APP_API_SUBSCRIPTION_URL: ws://erxes.domain.com/api/subscriptions
      NGINX_HOST: erxes.domain.com
    ports:
      - "127.0.0.1:3000:80"
    networks:
      - erxes-net
```