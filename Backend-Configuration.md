## Installing Apache
Now that you have your very own droplet, you need a way to serve content to your website! We will be using the Apache HTTP Server, or more commonly known as **Apache**, to accomplish that. There are other options such as Nginx and you can read more about it [here](https://www.digitalocean.com/community/tutorials/apache-vs-nginx-practical-considerations).

Lets update our packages in Linux, making sure we have the latest versions, by:
```Bash
sudo apt-get update
```
Then install Apache by:
```Bash
sudo apt-get install apache2
```
To help us host our python web application, we will be using the `mod_wsgi` Apache module. You can read more about their documentation [here](https://modwsgi.readthedocs.io/en/develop/). Install the module by:
```Bash
sudo apt-get install libapache2-mod-wsgi-py3
```
Enabling the module by:
```Bash
sudo a2enmod wsgi
```
## Installing Flask
Change to your project directory by:
```Bash
cd /var/www/<project>
```
Make sure you are within your virtual environment before you continue or activate by:
```Bash
source venv/bin/activate
```
Install Flask by:
```Bash
python3 -m pip install Flask
```
Don't forget to update the requirements for pip.
```Bash
python3 -m pip freeze > requirements.txt
```

## Configuring mod-wsgi
To setup our application path and enable our virtual environment for the server, we need a `WSGI` config file.
```Bash
sudo vim /var/www/<project>/app.wsgi 
```
Copy and paste the configuration.
```Python
import sys
import logging
logging.basicConfig(stream=sys.stderr)
sys.path.insert(0,"/var/www/<project>/")

activate_this = '/var/www/<project>/app/venv/bin/activate_this.py'
with open(activate_this) as file_:
    exec(file_.read(), dict(__file__=activate_this))

from app.app import app as application
application.secret_key = 'hunter2'
```

## Configuring Apache
Make the configuration file for Apache by;
```Bash
sudo vim /etc/apache2/sites-available/<project>.conf
```
Adjust the information accordingly and copy paste into the file. Don't forget to press `I` to initiated insert mode in vim.
```
WSGIPythonPath /var/www/<project>/app/venv/lib/python3.5/site-packages
<VirtualHost *:80>
        ServerName yourwebsite.com
        ServerAdmin root@ip

        WSGIDaemonProcess <process name> user=www-data group=www-data threads=5
        WSGIScriptAlias / /var/www/<project>/app.wsgi

        <Directory /var/www/<project>/app/>
            Order allow,deny
            Allow from all
        </Directory>
        Alias /static /var/www/<project>/app/static
        <Directory /var/www/<project>/app/static/>
            Order allow,deny
            Allow from all
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## Starting your Server
Disable the default configuration by:
```Bash
sudo a2dissite 000-default.conf
```
Enable your configuration and restart by:
```Bash
sudo a2ensite <project>.conf
sudo service apache2 restart
```

## Helpful Links
Here are some other resources you might find helpful.

[Creating a wsgi file] (http://flask.pocoo.org/docs/0.11/deploying/mod_wsgi/#creating-a-wsgi-file)