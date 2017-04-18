# General Installs
As `ubuntu` admin user.
```
sudo apt-get install fail2ban
sudo apt-get install multitail
sudo apt-get install aptitude
sudo apt-get install apache2 apache2-utils
sudo apt-get install libapache2-mod-php
sudo apt-get install php-pear
sudo apt-get install python-pip
sudo pip install ipython
sudo apt-get install mysql-server mysql-client
sudo apt-get install w3m
sudo apt install php7.0-mcrypt
sudo apt install php7.0-gd
sudo apt install php7.0-mbstring
```

# Laravel Install
## Administrator Efforts
As `ubuntu` admin user
```
mkdir Downloads
cd Downloads
curl -sS https://getcomposer.org/installer | php
sudo cp composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer
```

## Developer/Build Master Efforts
As `dev` non-admin user
### NOTE: 
Because development is taking place in a `working` directory that was based on a laravel.git repo uploaded to github as RateCount.git deployment has a few nuances.

### Make A Local Laravel Repo For Tracking Laravel Updates
Because Laravel updates their master repo from time to time, we will use this
local dir as a method of **tracking** their changes.

I am sure there may be a more elegant way around this... but for now this will work.

### Make a Laravel Directory SIMPLY FOR REFERENCE
```
cd /var/www/dev.ratecount.com
git clone https://github.com/laravel/laravel.git
cd laravel
composer install
composer update
```

### Log Version of laravel Reference dir
Output will be in `../Versions.log`
```
~/bin/laravel-and-ratecount-versions-logging.sh
```


### Install RateCount
As `dev` non-admin user
```
cd /var/www/dev.ratecount.com
git clone git@github.com:ratecount/RateCount.git public_html
cd public_html
composer install
composer update
php artisan --version  # NOTE this version
php artisan key:generate  # COPY that key `'base64:{HASH}'`
vim config/app.php  # Find in that `APP_KEY` and make it so
```
```
'key' => env('APP_KEY', 'base64:{HASH}'),
```
EXAMPLE:
```
'key' => env('APP_KEY', 'base64:HWwXuLukcbux8Bfu28T15RqcoyiWSUSCj2af8rTjCQM='),
```

### Log Version of the "laravel" version "IN" RateCount
Output will be in `../Versions.log`
```
~/bin/laravel-and-ratecount-versions-logging.sh
```

#### POST INSTALL DEPLOYEMENT CONSIDERATIONS
TODO: devise a plan to upgrade the RateCount laravel version.  I am thinking that honestly, the command `composer update` will get the latest version of RateCount for you.  Is this a good or bad thing in a production environment.

### TEST
https://dev.ratecount.com
And you should see a ratecount site working

### Track Laravel Version and RateCount Version
```

laravel_version=$(php artisan --version); git log | head -1 | awk -v date_time=$(date +%Y-%m-%d-%H:%M:%S) -v laravel_version=$laravel_verions '{printf("%s: RateCount Laravel VERSION:%s RATECOUNT COMMIT:%s\n", date_time, laravel_verion, $0);}' >> ../Versions.log
```