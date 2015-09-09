Trustroots runs on [DigitalOcean](https://www.digitalocean.com/?refcode=6dc078966c9c) (_referral link_) Ubuntu 14.04 droplet.

This is how to configure production server.

# Nginx

* Nginx v1.8.x
* Redirect port 80 to 443.
* Redirect non-www to www.
* Proxy traffic to port 3000 (NodeJS app) with [Passenger](https://www.phusionpassenger.com/) v5.x [Installation instructions](https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#install_on_debian_ubuntu)
* Serve /public/ directly with Nginx (without NodeJS in between).

Make sure `/etc/nginx/nginx.conf` has these:
```
passenger_root /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini;
# passenger_ruby /usr/bin/passenger_free_ruby;
passenger_nodejs /usr/local/bin/node;
passenger_show_version_in_header off;
```

##### `/etc/nginx/sites-enabled/trustroots_org.conf`:
```
# TRUSTROOTS.ORG
#
# Following tips from:
# http://mozilla.github.io/server-side-tls/ssl-config-generator/
# https://aralbalkan.com/scribbles/setting-up-ssl-with-nginx-using-a-namecheap-essentialssl-wildcard-certificate-on-digitalocean/

# Redirect non-www to www
server {
    listen 80;
    listen 443 ssl;
    server_name trustroots.org;
    return 301 https://www.trustroots.org$request_uri;

    # Don't disclose server version
    server_tokens off;

    # SSL certs
    ssl_certificate /etc/nginx/ssl/trustroots_org.cer;
    ssl_certificate_key /etc/nginx/ssl/trustroots_org_key.pem;
    ssl_session_timeout 5m;
    ssl_session_cache shared:SSL:50m;

    # Diffie-Hellman parameter for DHE ciphersuites, recommended 2048 bits
    #ssl_dhparam /etc/ssl/certs/trustroots_org_dhparam.pem;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_prefer_server_ciphers on;

    # HSTS
    add_header Strict-Transport-Security max-age=15768000;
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
    # Redirect all non-www traffic to www.
    if ($server_name != "www.trustroots.org") {
      rewrite ^ https://www.trustroots.org$request_uri? permanent;
    }

    # Maintenance mode
    #include /etc/nginx/sites-available/maintenance.conf;

    # Maximum allowed size of the client request body, 
    # specified in the “Content-Length” request header field
    client_max_body_size 10M;

    # Don't disclose server version
    server_tokens off;

    # Enable Passenger
    # https://www.phusionpassenger.com/
    passenger_enabled on;
    passenger_app_type node;
    passenger_app_env production;
    passenger_app_root /srv/trustroots;
    passenger_startup_file server.js;
    passenger_user www-data;
    passenger_min_instances 1;

    # Sticky sessions are required for long polling support (socket.io)
    passenger_sticky_sessions on;

    # Turn friendly error pages off for production
    passenger_friendly_error_pages off;

    # SSL certs
    ssl_certificate /etc/nginx/ssl/trustroots_org.cer;
    ssl_certificate_key /etc/nginx/ssl/trustroots_org_key.pem;
    ssl_session_timeout 5m;
    ssl_session_cache shared:SSL:50m;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_prefer_server_ciphers on;

    # HSTS
    add_header Strict-Transport-Security max-age=15768000;

    # Static files
    # To stop Nginx serving static files, set root to a
    # nonexistent directory, like this: root /nowhere;
    root /srv/trustroots/public;
}

passenger_pre_start https://www.trustroots.org/;
```

##### `/etc/nginx/sites-available/maintenance.conf`:
```
# Maintenance mode for everyone else except one IP:
set $maintenance 0;
if ($remote_addr != YOUR_WHITELISTED_IP) {
    set $maintenance 1;
}
if ($request_uri != "/maintenance") {
    set $maintenance "${maintenance}2";
}
if ($request_uri != "/maintenance.svg") {
    set $maintenance "${maintenance}3";
}
if ($request_uri != "/robots.txt") {
    set $maintenance "${maintenance}4";
}
if ($request_uri != "/favicon.ico") {
    set $maintenance "${maintenance}5";
}
if ($maintenance = 12345) {
    rewrite ^ https://www.trustroots.org/maintenance last;
    return 200;
}
location /robots.txt {
    default_type text/plain;
    alias /srv/trustroots/public/robots.txt;
}
location /favicon.ico {
    default_type image/x-icon;
    alias /srv/trustroots/public/favicon.ico;
}
location /maintenance.svg {
    default_type image/svg+xml;
    alias /srv/trustroots/public/maintenance/maintenance.svg;
}
location /maintenance {
    default_type text/html;
    alias /srv/trustroots/public/maintenance/index.html;
}
```

Test configuration by running `sudo nginx -t` and start/stop/restart nginx by `sudo service nginx {start|stop|restart|reload|force-reload|status|configtest|rotate|upgrade}`

# SSL
- From Namecheap.com (Mikael's account)
- See how to configure [[SSL-Certificate]].
- piwik.trustroots.org cert is at Trustroots Namecheap account and Piwik is hosted by [Pierre](https://github.com/pierreozoux/), so that cert doesn't need to be at our servers.
- [Check health](https://www.ssllabs.com/ssltest/analyze.html?d=trustroots.org)

# Backups
- Located at `/srv/backups/`
- Daily full backup of the server droplet by DigitalOcean
- Daily synced of backups directory to [S3](http://aws.amazon.com/s3/) (database & uploaded files).

## Configure backups
1. Install [AWS CLI](https://github.com/aws/aws-cli)
2. Make sure you have bucket `trustroots-backups` at [S3](http://aws.amazon.com/s3/) and give user access to that bucket
3. Create a config file with user's access keys `/srv/configs/aws.conf`: 
```
[default]
aws_access_key_id=ACCESS_KEY
aws_secret_access_key=SECRET_KEY
# Optional, to define default region for this profile.
region=eu-west-1
```
4. Add backup scripts for the [DB](https://github.com/Trustroots/trustroots/blob/master/scripts/backup-db.sh) and [files](https://github.com/Trustroots/trustroots/blob/master/scripts/s3backup.sh) by typing `sudo crontab -e` and add these lines:
```
# Backup Trustroots.org DB, once per hour (at x:00)
0 * * * * /srv/trustroots/scripts/backup-db.sh >/dev/null 2>&1

# Sync backup directory to AWS S3, once per hour (at x:10)
10 * * * * /srv/trustroots/scripts/s3backup.sh >/dev/null 2>&1
```

If your deployment runs DB migration scripts, create a backup prior to that by running `sudo bash /srv/trustroots/scripts/backup-db.sh`

#### Updating AWS client ([via](https://trepmal.com/2014/03/12/automating-backups-to-amazon-s3/))
- As in; it's not installed via python pip
- Test you have the latest; `aws --version`
- Update:
```
wget https://s3.amazonaws.com/aws-cli/awscli-bundle.zip
unzip awscli-bundle.zip
sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
```

# Database
* Install & setup [MongoDB](http://www.mongodb.org/) v2.x

# Swap
* Follow [these instructions](https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04)
* Swap file 4 Gt
* Set `vm.swappiness` to 30
* Set `vfs_cache_pressure` to 50

# Logs
* Setup [PaperTrail](https://papertrailapp.com/systems/setup).
* Setup [remote logging](http://help.papertrailapp.com/kb/configuration/configuring-centralized-logging-from-text-log-files-in-unix/) with [remote_syslog](https://github.com/papertrail/remote_syslog2). 
* Init remote_syslog at start with Cron, run `sudo crontab -e` and add `@reboot remote_syslog` there.

# Piwik Analytics
* [piwik.trustroots.org](https://piwik.trustroots.org)
* SaaS hosted by [Pierre](https://github.com/pierreozoux/) from [Indiehosters](https://indiehosters.net/).
* SSL cert at Trustroots Namecheap.com account ([check health](https://www.ssllabs.com/ssltest/analyze.html?d=piwik.trustroots.org)) 
* Pierre is managing DNS for it (also at Namecheap.com).

# People with rights to access the server, databases and statistics
Kasper, Callum, Mikael.