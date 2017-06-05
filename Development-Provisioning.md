# RACKSPACE MONITORING
Each is configured to email eellis@ninkware.com and bac3928@yahoo.com when alarms are tripped.
<pre>
Name                          | Entity     | Alarm Status         | Details
------------------------------|------------|----------------------|-------------------------
Bandwidth Monitoring for eth0 | Server-01  | 2                    | eth0
chHwKmYGYK                    | ene9PVwQHE |                      |
------------------------------|------------|----------------------|-------------------------
Filesystem                    | Server-01  | 1                    | /
chbDgMBaxs                    | ene9PVwQHE |                      |
------------------------------|------------|----------------------|-------------------------
Load Average                  | Server-01  | 1                    |
chZmfVQDqJ                    | ene9PVwQH  |                      |
------------------------------|------------|----------------------|-------------------------
Memory                        | Server-01  | 2                    |
chj0WQ8IOD                    | ene9PVwQH  |                      |
------------------------------|------------|----------------------|-------------------------
Ping Check                    | Server-01  | 1                    | 104.130.2.136 (IPv4)
chDQfGUTkW                    | ene9PVwQH  |                      |
------------------------------|------------|----------------------|-------------------------
</pre>

# RACKSPACE BACKUPS
Server-01 gets imaged every Saturday.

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
sudo apt install php7.0-mysql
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
cp config/.env.example config/.env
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

### TEST
https://dev.ratecount.com
And you should see a ratecount site working

### Log Version of the "laravel" version "IN" RateCount
Output will be in `../Versions.log`
```
cd /var/www/dev.ratecount.com/public_html
~/bin/laravel-and-ratecount-versions-logging.sh
```

#### EXAMPLE of `../Versions.log`
Notice the "APACHE INFO", that pertains to the `public_html` directory
```
2017-04-18-03:45:39: LARAVEL VERSION:Laravel Framework 5.4.19 - GIT HASH:commit d905b2e7bede2967d37ed7b260cd9d526bb9cabd -- located:/var/www/dev.ratecount.com/laravel
2017-04-18-03:45:44: PUBLIC_HTML VERSION:Laravel Framework 5.4.19 - GIT HASH:commit 8f312ba62d408fc21822e700becbb4055d2ae1df -- located:/var/www/dev.ratecount.com/public_html
2017-04-18-03:45:44: APACHE INFO: /etc/apache2/sites-enabled/dev.ratecount.com.conf:13: DocumentRoot /var/www/dev.ratecount.com/public_html/public/
2017-04-18-03:45:44: APACHE INFO: /etc/apache2/sites-enabled/dev.ratecount.com.conf:16: <Directory /var/www/dev.ratecount.com/public_html/public>

```

#### POST INSTALL DEPLOYEMENT CONSIDERATIONS
TODO: devise a plan to upgrade the RateCount laravel version.  I am thinking that honestly, the command `composer update` will get the latest version of RateCount for you.  Is this a good or bad thing in a production environment.

# MYSQL SETTINGS
`/etc/mysql/my.cnf` under the `[mysqld]` section
```ini
# CUSTOM
innodb-large-prefix = ON
```
```bash
sudo service mysql stop
sudo service mysql start
```
## IN your `config/database.php`
Use these settings to make life easier

```ini
            'charset'   => 'utf8',
            'collation' => 'utf8_unicode_ci',
```

# HOWTO
## Install mariadb in place of mysql
Danger, you may have to, if you have existing db, migrate data.  All depends on how mariadb installs
```bash
sudo apt remove --purge mysql-server mysql-client mysql-common
sudo apt autoremove
sudo apt autoclean
sudo apt install mariadb-server mariadb-client mariadb-common
```
### debian.cnf
Yes, this will torture you. Especially if you use `mysql_native_password` below.
```bash
cd /etc/mysql
sudo cp -p debian.cnf debian.cnf.v00
vim debian.cnf # and place your root password in the password section as such
```
```ini
password = whateveryourpasswordis
```

### mysql -uroot -p Not Working
```
sudo systemctl stop mysql
sudo mysqld_safe --skip-grant-tables --skip-networking 
mysql -uroot -p
```
```sql
MariaDB [mysql]> select User, Host, plugin from mysql.user;
```
If you see `unix_socket`, then change that to 
`mysql_native_password`
```sql
MariaDB [mysql]> update user set plugin="mysql_native_password";
```
```bash
sudo kill `cat /var/run/mysqld/mysqld.pid`
sudo systemctl start mysql
```
Try that root password again.  Note, you may need to change your root password, in case you forgot it.

