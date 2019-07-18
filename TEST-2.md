Requirements: DO THE REQUIREMENTS COMMAND FIRST BEFORE ANYTHING ELSE // I WILL BE MENTIONING LINES, TO MAKE IT EASIER TO FOLLOW, YOU CAN GO HERE https://github.com/exodus4d/pathfinder/wiki/Nginx AND https://github.com/exodus4d/pathfinder/tree/master/app TO SEE WHICH LINE I AM TALKING ABOUT IN PARTICULAR FILES //

sudo su

apt update

apt upgrade

apt install nginx 

apt install php7.2-curl php7.2-mbstring php7.2-dom php7.2-gd unzip apache2-utils php7.2-mysql

apt install composer

Installation:

cd /var/www

git clone https://github.com/exodus4d/pathfinder.git

cd pathfinder

composer install

cd /etc/php/7.2/cli

sudo nano php.ini

FIND ;extension list and remove ; in front of extension=mysql, extension=mbstring, extension=gd2, extension=gd extension=dom

Save (F2)

cd /var/www/pathfinder

composer install

cd public

sudo mkdir logs

cd /etc/nginx

mv nginx.conf nginx.conf_

wget https://gist.githubusercontent.com/exodus4d/c57064ac55e64b831a31/raw/472e04c59559c9a63e8d62822d7da22abd06c29f/nginx.conf

sudo nano nginx.conf  // 

change user nginx nginx TO user www-data www-data, and go down to the previous to last line, and put # at the start of it, and then F2 to save

cd sites-enabled

 wget https://gist.githubusercontent.com/exodus4d/791f2742e6b2ee5ef481/raw/3f323aa122e35d8e2cce8959d72e3869e6b53074/pathfinder.conf

sudo nano pathfinder.conf //

sudo apt install php7.2-fpm

cd /var/www

chown -R www-data:www-data pathfinder/*

sudo nano /etc/php/7.2/fpm/php.ini //DO THE SAME AS ABOVE

sudo apt install mysql-server

sudo mysql_secure_installation //go through this, and press Y to everything

mysql

CREATE DATABASE pathfinder;

CREATE DATABASE eve_universe;

CREATE USER 'pathfinder'@'localhost' IDENTIFIED BY 'password'; //CHANGE THE PASSWORD, BUT KEEP THE ' '

GRANT ALL PRIVILEGES ON *.* TO 'pathfinder'@'localhost';

FLUSH PRIVILEGES;

cd /var/www/pathfinder/app

sudo nano environment.ini // edit that with the proper info

htpasswd -c /etc/nginx/.setup_pass username

sudo service nginx restart

IF YOU DID IT CORRECTLY, YOU SHOULD NOW HAVE EVERYTHING WORKING // CONNECT TO YOUR SETUP WITH DOMAIN.COM/SETUP AND ENTER THE CREDENTIALS WE JUST MADE WITH THE htpasswd COMMAND