##Deploying to Production
```Bash
ssh user@domain
...
cd /var/www/cs373-idb
git pull origin master
service apache2 restart
```