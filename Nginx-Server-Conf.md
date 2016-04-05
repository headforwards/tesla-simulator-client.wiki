# Sample Nginx server

    server {
                listen 80 default_server;
                listen [::]:80 default_server ipv6only=on;

                root /tesla/tesla-simulator-client;
                index index.html index.htm;
                # Make site accessible from http://localhost/
                server_name localhost;

                location /example {
                        alias /tesla/tesla-simulator-examples;
                        index index.html index.htm;

                }

                location /socket.io {
                        proxy_set_header Upgrade $http_upgrade;
                        proxy_set_header Connection "upgrade";
                        proxy_http_version 1.1;
                        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                        proxy_set_header Host $host;
                        proxy_pass http://localhost:4000/socket.io;
                        proxy_redirect off;
                        proxy_buffering off;
                }

                location /api {
                        proxy_set_header Host $host;
                        proxy_pass http://localhost:4000/api;
                        proxy_redirect off;
                        proxy_buffering off;
                }

                location /oauth {
                        proxy_set_header Host $host;
                        proxy_pass http://localhost:4000/oauth;
                        proxy_redirect off;
                        proxy_buffering off;
                }
        }

