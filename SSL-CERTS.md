# SSL CERTS
## Generate
### uat

#### Through Comodo
##### Generate
Follow the on line instructions of comodo that will likely ask for the `crt` and the `csr` and possibly the `key`.
```sh
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout /etc/ssl/private/uat-comodo.key -out /etc/ssl/certs/uat_ratecount_com.crt

openssl req -nodes -newkey rsa:2048 -keyout /etc/ssl/private/uat-comodo.key -out /etc/ssl/private/uat-comodo.csr
```
##### Utilize
Once you get a set of files from comodo that will contain a `.crt` and a `ca-bundle` place those two files in their appropriate location.

```apache
    SSLEngine On
    SSLCertificateFile /etc/ssl/certs/uat_ratecount_com.crt
    SSLCertificateKeyFile /etc/ssl/private/uat-comodo.key
    SSLCertificateChainFile /etc/ssl/certs/uat_ratecount_com.ca-bundle
```
Then make sure you restart apache2.
```sh
sudo service apache2 stop
sudo service apache2 start
```

# RESOURCES
[Helpful openssl commands for making and examining certs, csrs and keys](https://www.sslshopper.com/article-most-common-openssl-commands.html)

> Written with [StackEdit](https://stackedit.io/).