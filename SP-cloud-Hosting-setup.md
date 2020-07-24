### 1) Create instance from custom images and name it with order number and plan

Eg: professional-1780

 - Open http & https traffic
 - Add static IP for the instance

### 2) Login to the instance using ssh and go to following directory

`cd /var/www/html/seopanel`

`vi config/sp-config.php`

- Replace existing IP with current static ip of new instance

`mv install_430 install`

`git remote set-url origin https://github.com/seopanel/Seo-Panel.git`

`git pull`

### 3) Upgrade Seo Panel to latest version by taking following link in browser

http://STATIC_IP/install/upgrade.php

### 4) Final Steps

`mv install install_XXXXX`

### 5) Setup cron job

`crontab -e`

`*/15 * * * * php /var/www/html/seopanel/cron.php`






