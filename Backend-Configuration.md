##Installing Apache
Now that you have your very own droplet, you need to install a web server software that will serve your website! We will be using the Apache HTTP Server, or more commonly known as **Apache**, for its widespread support in the community. There are other options such as Nginx and you can read more about it [here](https://www.digitalocean.com/community/tutorials/apache-vs-nginx-practical-considerations).

First lets update our packages in Linux, making sure we have the latest versions, by:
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
Finally enable the mod by:
```Bash
sudo a2enmod wsgi
```
##Configuring Apache

##Configuring mod-wsgi

##Installing Flask