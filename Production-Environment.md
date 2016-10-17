##Deploying to Production
```Bash
ssh user@domain
...
cd /var/www/cs371-idb
git pull origin master
service apache2 restart
```