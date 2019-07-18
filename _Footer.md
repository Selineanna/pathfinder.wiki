Requirements: DO THE REQUIREMENTS COMMAND FIRST BEFORE ANYTHING ELSE // I WILL BE MENTIONING LINES, TO MAKE IT EASIER TO FOLLOW, YOU CAN GO HERE https://github.com/exodus4d/pathfinder/wiki/Nginx AND https://github.com/exodus4d/pathfinder/tree/master/app TO SEE WHICH LINE I AM TALKING ABOUT IN PARTICULAR FILES //

sudo su

apt update

apt upgrade

apt install nginx php7.2-gd php7.2-mysql mysql-server unzip php7.2-dom php7.2-mbstring composer php7.2-curl php-fpm apache2-utils

Installation:

cd /var/www

git clone https://github.com/exodus4d/pathfinder.git

cd pathfinder

composer install

cd public

sudo mkdir logs

cd /etc/nginx

mv nginx.conf nginx.conf_

wget https://gist.githubusercontent.com/exodus4d/c57064ac55e64b831a31/raw/472e04c59559c9a63e8d62822d7da22abd06c29f/nginx.conf // ignore this part: this is the nginx.conf file //

sudo nano /etc/nginx/nginx.conf

//EDIT THE PREVIOUS TO LAST LINE //

 include /etc/nginx/sites-enabled/*.conf;

//THE DOWNLOAD FILE'S PATH IS WRONG!!! IT USES _ INSTEAD OF -


cd sites-enabled

wget https://gist.githubusercontent.com/exodus4d/791f2742e6b2ee5ef481/raw/3f323aa122e35d8e2cce8959d72e3869e6b53074/pathfinder.conf

sudo nano pathfinder.conf

#line 11 url www.domain.com // or // subdomain.domain.com // MAKE SURE THERE IS NO / AT THE END

comment out lines from 6 to 30, and lines 34, 35, and 116

#line 38 should be url www.domain.com // or // subdomain.domain.com

line 41 should be root   /var/www/pathfinder/public;

lines 49, and 50 should be commented out (put # at the start of the line)

lines 56, and 57 should be:

  access_log /var/www/pathfinder/public/logs/nginx_access.log main_ext if=$log_production;

  error_log /var/www/pathfinder/public/logs/nginx_error.log warn;

line 77 should be     fastcgi_pass unix:/run/php/php7.2-fpm.sock;

F2 to save

sudo nano /etc/nginx/nginx.conf

edit line 5 user www-data www-data;

F2 to save

cd /var/www

chown -R www-data:www-data pathfinder/* 

//this will make www.data user who is the default user under ubuntu, and php-fpm

sudo nano /etc/php/7.2/cli/php.ini

//FIND ;extension LIST

REMOVE ; IN FRONT OF extension=gd2, extension=mbstring, extension=curl, extension=pdo_mysql

cd /etc/php/7.2/fdpm

nano php.ini

//DO THE SAME AS IN THE PREVIOUS PHP.INI FILE //



DATABASE SETUP:

mysql_secure_installation

//when prompted for the plugin, just press Y
//you should press Y for all of these
 // it doesn't matter where you do this
// READ EVERYTHING CAREFULLY, AND REMEMBER THE PASSWORDS, AND USERNAMES YOU SET UP HERE!!!!!! //

mysql //just type mysql into the terminal, and it doesn't matter where you are //

CREATE DATABASE pathfinder;

CREATE DATABASE eve_universe;

CREATE USER 'pathfinder'@'localhost' IDENTIFIED BY 'password';

 // PASWORD MUST HAVE 8 CHARACTERS, ONE UPPER, AND LOWERCASE, AND A SPECIAL CHARACTER // USERNAME DOESN'T HAVE TO BE PATHFINDER // KEEP THE ' ' AND PUT YOUR PASSWORD BETWEEN THEM //

GRANT ALL PRIVILEGES ON pathfinder.* TO 'pathfinder'@'localhost';

FLUSH PRIVILEGES;

\q //this will exit out of mysql




cd /var/www/pathfinder/app

sudo nano environment.ini

//YOU CAN SWAP LINE 7 AND 56, SO LINE 7 IS PRODUCTION, AND 56 IS DEVELOP //

LINE 14 SHOULD BE THE URL subdomain.domain.com //SUBDOMAIN IS THE NAME YOU SET UP IN DNS RECORDS FOR YOUR DOMAIN //MAKE SURE THERE IS NO TRAILING / AT THE END //

//YOU SHOULD REMOVE  {{@SCHEME}} IN FRONT OF THE URL! THE ONLY THING AFTER THE = SHOULD BE =   PATHFINDER.DOMAIN.COM

DB_UNIVERSE_USER should be pathfinder (that is the name we chose in the mysql database)

DB_UNIVERSE_PASS should be the password you set earlier

REGISTER https://developers.eveonline.com/applications //Connection type should be Auth & API // SCOPES CAN JUST BE LEFT CLICK MASHED ON // CALLBACK URL SHOULD BE WHATEVER YOU SET YOUR DOMAIN TO BEFORE IN PREVIOUS CONFIG FILES /sso/callbackAuthorization

EXAMPLE: pathfinder.domain.com/sso/callbackAuthorization

//IF YOU SWAPPED LINES 7, AND 56 MAKE SURE TO READ THIS // THESE INSTRUCTIONS ARE FOR THE FIRST SERVER BLOCK //IF YOU DID NOT SWAP LINES 7, AND 56, THEN DO THE SAME, BUT FROM LINE 56 DOWN //

CCP_SSO_URL  https://login.eveonline.com

CCP_SSO_CLIENT_ID SHOULD BE THE ONE YOU GOT BEFORE

EXAMPLE: CCP_SSO_CLIENT_ID YYYYYYYYYYYYYYYYYYY

CCP_SSO_SECRET_KEY SAME AS ABOVE

CCP_SSO_DOWNTIME 11:00


CHANGE CCP_ESI_DATASOURCE TO tranquility

CHANGE CCP_ESI_URL TO  https://esi.evetech.net



//!!!SETTING UP A CRONJOB!!!///

crontab -e

//WHEN PROMPTED FOR A TEXT EDITOR, PRESS 1 FOR NANO//

//SCROLL DOWN TO WHERE THERE ARE NO # AT THE START, AND ADD THE BOTTOM LINE // MAKE SURE TO ADD A SPACE BETWEEN EACH *

***** cd /var/www/pathfinder; sudo -u www-data php index.php /cron >> /var/log/cron-www/pathfinder.log 2>&1

//ADD A SPACE BETWEEN EVERY *
EXIT OUT OF IT

htpasswd -c /etc/nginx/.setup_pass username //USERNAME CAN BE CHANGED // IF IT COMPLAINS ABOUT APACHE-UTILS, THEN JUST DO SUDO APT INSTALL APACHE2-UTILS, OR WHICHEVER PACKAGE IT WANTS YOU TO INSTALL // REMEMBER THE USERNAME, AND PASSWORD //YOU WILL NEED THEM FOR THE NEXT STEP //

GO TO YOUR WEBSITE'S PATHFINDER AND ADD /SETUP AT THE END OF THE URL
EXAMPLE: PATHFINDER.DOMAIN.COM/SETUP

IT WILL ASK YOU TO ENTER YOUR USERNAME, AND PASSWORD (THE ONE YOU JUST SET UP)

CLICK THROUGH ALL THE SETUPS, AND THEN FIX TABLES, AND SET UP AGAIN IF YOU WANT TO
ONCE DONE

BACK TO THE TERMINAL NOW

sudo nano /var/www/pathfinder/app/routes.ini

PUT # IN FRONT OF LINE 6 NOW AND SAVE THE FILE (F2)


///MAKING YOUR DOMAIN HTTPS///

https://certbot.eff.org/instructions
SOFTWARE: NGINX
SYSTEM: UBUNTU 18.04 (bionic)

FOLLOW THE INSTRUCTIONS
WHEN IT ASKS YOU ABOUT REDIRECTING, MAKE SURE YOU PICK THE OPTION THAT WILL REDIRECT

IF EVERYTHING WORKED, YOUR WEBSITE SHOULD NOW HAVE PATFINDER UP, AND RUNNING!





