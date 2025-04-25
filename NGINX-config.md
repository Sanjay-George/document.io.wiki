```
server {
    server_name document-io.tech www.document-io.tech;

    # Default route to UI (port 3000)
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Route /api/* to backend (port 5000)
    location /api/ {
        # Block PUT, POST, DELETE methods
        if ($request_method !~ ^(GET|OPTIONS)$) {
            return 405;
        }

        # Remove /api prefix when forwarding to backend
        rewrite ^/api/(.*) /$1 break;
        
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/document-io.tech/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/document-io.tech/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot



}
server {
    if ($host = www.document-io.tech) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = document-io.tech) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name document-io.tech www.document-io.tech;
    return 404; # managed by Certbot




}
server {
    if ($host = document-io.tech) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name document-io.tech www.document-io.tech;
    return 404; # managed by Certbot


}
```