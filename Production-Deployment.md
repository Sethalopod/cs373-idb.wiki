## Logging into the Server
First you need to log in to your server with:
```Bash
ssh root@yourdomainIP
```
## Updating the master 
Make sure you have your master branch is up-to-date by:
```Bash
cd /var/www/yourPoject
git pull origin master
```
## Deploying to Production
If you only updated the configuration for apache or mod-wsgi, this will suffice.
```Bash
service apache2 reload
```
Otherwise, if you made changes to the content of the application, restart the service by:
```Bash
service apache2 restart
```