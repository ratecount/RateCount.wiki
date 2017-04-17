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
```
cd /var/www/dev.ratecount.com
git clone https://github.com/laravel/laravel.git
mv laravel/* .
mv laravel/.* .
rmdir laravel
composer install
git clone https://github.com/laravel/laravel.git  #YES
# We do that clone again so that we can use that repo to keep us up to date with Laravel versions and changes.
```

### Install RateCount
As `dev` non-admin user
```
cd /var/www/dev.ratecount.com
git clone git@github.com:ratecount/RateCount.git
diff -r laravel RateCount
```
Use that `diff` above to determine what files to copy from RateCount into the `/var/www/dev.ratecount.com` directory.  Many will be modifications of the default laravel.

### NEXT IS SUPER IMPORTANT
After the copy of what RateCount has do this
```
cd /var/www/dev.ratecount.com
composer update
```

### TEST
https://dev.ratecount.com
And you should see a ratecount site working

# TODO
Devise a smoother way of updating the various envs (dev, qa, act, prod) without this tedious effort of comparing laravel default with RateCount repo.