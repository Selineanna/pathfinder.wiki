Requirements: DO THE REQUIREMENTS COMMAND FIRST BEFORE ANYTHING ELSE // I WILL BE MENTIONING LINES, TO MAKE IT EASIER TO FOLLOW, YOU CAN GO HERE https://github.com/exodus4d/pathfinder/wiki/Nginx AND https://github.com/exodus4d/pathfinder/tree/master/app TO SEE WHICH LINE I AM TALKING ABOUT IN PARTICULAR FILES //

sudo su

apt update

apt upgrade

apt install nginx 

sudo apt install php7.4-curl php7.4-mbstring php7.4-dom php7.4-gd unzip apache2-utils php7.4-mysql

apt install composer

Installation:

cd /var/www

git clone https://github.com/exodus4d/pathfinder.git

cd pathfinder

composer install

cd public

mkdir logs

cd /etc/php/7.4/cli

sudo nano php.ini

FIND (CTRL + W, and type ;ext) ;extension list and remove ; in front of extension=mbstring, extension=gd2, extension=mysqli, extension=curl, extension=pdo_mysqli

Find max_input_vars, and change the number to 3000


Save (F2)


cd /etc/nginx

mv nginx.conf nginx.conf_

wget https://gist.githubusercontent.com/Selineanna/7d3d3e8df405a47e30c71f8e51429445/raw/13f34ea0354a9f95ffdef30c9045b9eece669c6a/nginx.conf

cd sites-enabled

wget https://gist.githubusercontent.com/Selineanna/f0e7b21bff63d1e01f36827dc2e642f1/raw/3aeaf71499547a97bebb35f039c76bd372fd5557/pathfinder.conf

sudo nano pathfinder.conf

//REPLACE THE DOMAIN IN THE CONFIG FILE WITH YOURS// It does not have to use http, or https here//

F2 TO SAVE

sudo apt install php7.4-fpm

cd /var/www

chown -R www-data:www-data pathfinder/*

sudo nano /etc/php/7.4/fpm/php.ini //DO THE SAME AS ABOVE

sudo apt install mysql-server

sudo mysql_secure_installation //go through this, and press Y to everything

mysql

CREATE DATABASE pathfinder;

CREATE DATABASE eve_universe;

CREATE USER 'pathfinder'@'localhost' IDENTIFIED BY 'password';

// WHERE 'PASSWORD' PUT YOUR OWN PASSWORD !!! KEEP ' ' !!!!

GRANT ALL PRIVILEGES ON * . * TO 'pathfinder'@'localhost';      //REMOVE THE SPACE BETWEEN THE DOT AND BOTH ASTERISKS

FLUSH PRIVILEGES;


\q          // this will exit out of mysql

#######################################################################################################              
[MAKE YOUR APP HERE](https://developers.eveonline.com/) WE WILL USE THIS IN THE NEXT STEP                            

CALLBACK URL SHOULD BE https://mydomain.com/sso/callbackAuthorization OR IF IT IS ON A SUBDOMAIN (example:                pathfinder.mydomain.com) THEN MAKE IT https://pathfinder.mydomain.com/sso/callbackAuthorization                                       
                                                                                                                     
#######################################################################################################

cd /var/www/pathfinder/app

sudo nano environment.ini

//edit that with the proper info 

//EDIT LINE 14 with your domain url

//EXAMPLE BELOW//

 URL                         =   https://staymadandstaybad.com

OR https://pathfinder.staymandandstaybad.com

//MAKE SURE TO MATCH THE URL EXACTLY WITH THE EVE DEVELOPERS APP //

//IF YOU USE HTTP ON YOUR [APP](https://developers.eveonline.com/) CALLBACK URL, THE DEPLOYMENT URL HAS TO USE HTTP, SAME GOES FOR HTTPS. IF THE CALLBACK URL USES HTTPS, YOUR DEPLOYMENT URL HAS TO BE HTTPS //

//DB_PF_USER SHOULD BE PATHFINDER 

//DB_PF_PASS SHOULD BE THE ONE YOU SET UP EARLIER  WHEN WE MADE THE PATHFINDER USER

//DB_UNIVERSE_USER SHOULD BE PATHFINDER, AND THE PASSWORD UNDER DB_UNIVERSE_PASS IS THE SAME AS FOR DB_PF_PASS //

//LINE 9 SHOULD BE [ENVIRONMENT.PRODUCTION]

//LINE 7 SHOULD BE SERVER                      =   PRODUCTION

//LINE 30 SHOULD BE https://login.eveonline.com    // CCP_SSO_CLIENT_ID SHOULD BE THE ONE YOU GOT FROM THE ABOVE LINK //SAME FOR CCP_SSO_SECRET_KEY

//LINE 37 SHOULD BE tranquility

//LINE 83 URL SHOULD BE CHANGED TO https://sisilogin.testeveonline.com

//LINE 90 SHOULD BE singularity

F2 to save

htpasswd -c /etc/nginx/.setup_pass username

//REPLACE THE USERNAME ABOVE WITH WHATEVER USERNAME YOU WANT // REMEMBER THAT USERNAME //

sudo service nginx restart

// CONNECT TO YOUR SETUP WITH DOMAIN.COM/SETUP AND ENTER THE CREDENTIALS WE JUST MADE WITH THE htpasswd COMMAND

//CLICK THROUGH ALL THE SETUP BUTTONS (BOTH DATABASES), AND MAKE SURE TO CLICK ON FIX COLUMNS/KEYS

//SCROLL DOWN TO ADMINISTRATOR AND IMPORT STRUCTURE DATA, AND SHIPS DATA

//ONCE DONE DO THE FOLLOWING

## DO NOT TRY TO LOG IN USING SSO JUST YET ##

cd /var/www/pathfinder/export/sql

unzip eve_universe.sql.zip

mysql -u pathfinder -p eve_universe < eve_universe.sql

//REPLACE PATHFINDER WITH THE USERNAME THAT YOU MADE FOR THE DATABASE BEFORE //

NOW GO BACK TO /SETUP, AND SCROLL DOWN TO INDEX DATA, AND CLICK ON "BUILD SYSTEM INDEX" //

sudo nano /var/www/pathfinder/app/routes.ini

PUT ; IN FRONT OF LINE 6

F2 TO SAVE



CRON:

https://github.com/exodus4d/pathfinder/wiki/Cronjob

_**Important: Block user access to [YOUR_DOMAIN]/cron (e.g. by a .htaccess file). Crontab will trigger index.php bei CLI. If you don´t want to use .htaccess files (e.g. using Nginx server), you could alternatively edit cron.ini end set "web" access to "false.**_



LET'S ENCRYPT INSTRUCTIONS

CERTBOT IS INSTALLED AS A SNAP NOW, IGNORE THE STUFF BELOW, BUT IT'LL STAY FOR REFERENCE.

sudo apt-get update

sudo apt-get install software-properties-common

sudo add-apt-repository universe

sudo add-apt-repository ppa:certbot/certbot

sudo apt-get update

sudo apt-get install certbot python-certbot-nginx 

sudo certbot --nginx

//WHEN IT ASKS YOU ABOUT REDIRECTING MAKE SURE TO PICK NUMBER 2 (REDIRECT EVERYTHING)

IF YOU DID IT CORRECTLY, YOU SHOULD NOW HAVE EVERYTHING WORKING
