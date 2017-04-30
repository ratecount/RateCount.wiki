# SUMMARY
This documentation is about deployment/release processes

# DEVELOPMENT RELEASE PROCESS
Development process.

## SSH in as `dev` User
```
cd /var/www/dev.ratecount.com/public_html
git fetch
git checkout {branch}
composer update
```