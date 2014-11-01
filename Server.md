# Nginx

* Redirect port 80 to 443.
* Proxy traffic to port 3000 (NodeJS app)

File `/etc/nginx/conf.d/trustroots.org.conf`:

```
server {
    listen       80;
    server_name  trustroots.org;
    return       301 https://www.trustroots.org$request_uri;
}

server {
    listen       80;
    server_name  www.trustroots.org;
    return       301 https://www.trustroots.org$request_uri;
}

server {
    listen 443;

    server_name www.trustroots.org;

    ssl on;
    ssl_certificate /etc/ssl/certs/trustroots_org.ca-bundle;
    ssl_certificate_key /etc/ssl/private/trustroots_org.key;

    # enables all versions of TLS, but not SSLv2 or 3 which are weak and now deprecated.
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

    # Disables all weak ciphers
    ssl_ciphers ssl_ciphers "ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES25$

    ssl_prefer_server_ciphers on;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

# Cron
`sudo crontab -e`

Add [DB backup script](https://github.com/Trustroots/trustroots/blob/master/scripts/backup-db.sh) to cronjobs:
```
@daily /srv/trustroots/scripts/backup-db.sh
```

# Backups
`/srv/backups/`