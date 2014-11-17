[DigitalOcean](https://www.digitalocean.com/) dropplet

# Nginx

* Redirect port 80 to 443.
* Proxy traffic to port 3000 (NodeJS app) with [Passenger](https://www.phusionpassenger.com/)

File `/etc/nginx/sites-enabled/trustroots_org.conf`:

```
# TRUSTROOTS.ORG
#
# Following tips from:
# http://mozilla.github.io/server-side-tls/ssl-config-generator/
# https://aralbalkan.com/scribbles/setting-up-ssl-with-nginx-using-a-namecheap-essentialssl-wildcard-certificate-on-digitalocean/

# Redirect non-www to www
server {
    listen 80;
    server_name trustroots.org;
    return 301 https://www.trustroots.org$request_uri;
}

# - Enable SSL
# - Redirect non SSL to SSL
# - Enable Passenger
server {
    listen 80;
    listen 443 ssl;
    listen [::]:443 ipv6only=on;
    server_name www.trustroots.org;

    # Redirect all non-SSL traffic to SSL.
    if ($ssl_protocol = "") {
      rewrite ^ https://$host$request_uri? permanent;
    }

    # Enable Passenger
    # https://www.phusionpassenger.com/
    passenger_app_root /srv/trustroots;
    passenger_enabled on;
    passenger_app_type node;
    passenger_startup_file server.js;
    passenger_user trustroots;
    passenger_app_env production;
    passenger_set_cgi_param _PASSENGER_NODE_CONTROL_SERVER 1;

    # Sticky sessions are required for long polling support (socket.io)
    passenger_sticky_sessions on;
    passenger_min_instances 1;

    # Turn friendly error pages off for production
    passenger_friendly_error_pages off;


    # SSL certs
    ssl_certificate #####/trustroots_org.cer;
    ssl_certificate_key #####/trustroots_org_key.pem;

    ssl_session_timeout 5m;
    ssl_session_cache shared:SSL:50m;

    # Diffie-Hellman parameter for DHE ciphersuites, recommended 2048 bits
    #ssl_dhparam /etc/ssl/certs/trustroots_org_dhparam.pem;

    # intermediate configuration. tweak to your needs.
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GC$
    ssl_prefer_server_ciphers on;

    # HSTS
    add_header Strict-Transport-Security max-age=15768000;

    # Static files
    root /srv/trustroots/public;
}

passenger_pre_start https://www.trustroots.org/;
```

# Cron
`sudo crontab -e`

Add [DB backup script](https://github.com/Trustroots/trustroots/blob/master/scripts/backup-db.sh) to cronjobs:
```
@daily /srv/trustroots/scripts/backup-db.sh
```

# Backups
`/srv/backups/`

# Database
* [MongoDB](http://www.mongodb.org/)