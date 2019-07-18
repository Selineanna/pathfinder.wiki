Requirements: DO THE REQUIREMENTS COMMAND FIRST BEFORE ANYTHING ELSE

apt install php7.2-gd nginx php7.2-mysql mysql-server unzip php7.2-dom php7.2-mbstring composer php7.2-curl php-fpm

Installation: git clone https://github.com/exodus4d/pathfinder.git

cd /var/www/pathfinder

composer install

cd /etc/nginx

mv nginx.conf nginx.conf_

wget https://gist.github.com/c57064ac55e64b831a31.git // ignore this part: this is the nginx.conf file //

cd sites-enabled

wget https://gist.githubusercontent.com/exodus4d/791f2742e6b2ee5ef481/raw/3f323aa122e35d8e2cce8959d72e3869e6b53074/pathfinder.conf

sudo nano pathfinder.conf

#line 11 url www.domain.com // or // subdomain.domain.com

comment out lines from 6 to 30, and lines 34, 35, and 116

#line 38 should be url www.domain.com // or // subdomain.domain.com

line 41 should be root   /var/www/pathfinder;

lines 56, and 57 should be:

  access_log /var/www/pathfinder/public/logs/nginx_access.log main_ext if=$log_production;

  error_log /var/www/pathfinder/public/logs/nginx_error.log warn;

line 77 should be     fastcgi_pass unix:/run/php/php7.2-fpm.sock;
F2 to save

sudo /etc/nginx/nginx.conf

edit line 5 user www-data www-data;

F2 to save

cd /var/www

chown -R www-data:www-data pathfinder/*         //this will make www.data user is the default user under ubuntu, and php-fpm



DATABASE SETUP:

mysql_secure_installation // it doesn't matter where you do this
// READ EVERYTHING CAREFULLY, AND REMEMBER THE PASSWORDS, AND USERNAMES YOU SET UP HERE!!!!!! //

mysql //just type mysql into the terminal, and it doesn't matter where you are //

CREATE DATABASE pathfinder;

CREATE DATABASE eve_universe;

CREATE USER 'pathfinder'@'localhost' IDENTIFIED BY 'password'; // PASWORD MUST HAVE 8 CHARACTERS, ONE UPPER, AND LOWERCASE, AND A SPECIAL CHARACTER // USERNAME DOESN'T HAVE TO BE PATHFINDER //

GRANT ALL PRIVILEGES ON *.* TO 'pathfinder'@'localhost';

FLUSH PRIVILEGES;

\q //this will exit out of mysql




cd /var/www/pathfinder/app

sudo nano environment.ini

//YOU CAN SWAP LINE 7 AND 56, SO LINE 7 IS PRODUCTION, AND 56 IS DEVELOP //

LINE 14 SHOULD BE THE URL subdomain.domain.com //SUBDOMAIN IS THE NAME YOU SET UP IN DNS RECORDS FOR YOUR DOMAIN

DB_UNIVERSE_USER should be pathfinder (that is the name we chose in the mysql database)

DB_UNIVERSE_PASS should be the password you set earlier

REGISTER https://developers.eveonline.com/applications //Connection type should be Auth & API // SCOPES CAN JUST BE LEFT CLICK MASHED ON // CALLBACK URL SHOULD BE WHATEVER YOU SET YOUR DOMAIN TO BEFORE IN PREVIOUS CONFIG FILES /sso/callbackAuthorization

EXAMPLE: pathfinder.domain.com/sso/callbackAuthorization

//IF YOU SWAPPED LINES 7, AND 56 MAKE SURE TO READ THIS //





