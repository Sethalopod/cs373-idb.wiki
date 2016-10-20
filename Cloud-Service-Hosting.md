###Choosing a Cloud Service
There are many services today that offer cloud hosting. Popular choices include:  
- [Amazon Web Services](https://aws.amazon.com/) :crown:
- [Azure](https://azure.microsoft.com/en-us/) :crown:
- [DigitalOcean](https://www.digitalocean.com/) :crown:
- [Google Cloud](https://cloud.google.com/)
- [Heroku](https://www.heroku.com/)
- [Rackspace](https://www.rackspace.com/)

:crown: Are provided via the [Github Education Pack](https://education.github.com/pack) assuming you are a student( ¯\\\_(ツ)_/¯ ) If you don't have one we highly recommend you request one ASAP!

For this project, we will go with :droplet:DigitalOcean:droplet:!

###Obtaining credits
To claim $50 worth of DigitalOcean credits in the [Github Education Pack](https://education.github.com/pack), simply click `Get Your Pack` and follow the unique link under DigitalOcean for your own offer code.

###Spinning your droplet
All you need now is an account and a droplet. So go ahead and create an account [here](https://cloud.digitalocean.com/registrations/new).  

Once that is done, click on `Create Droplet` in your top right corner of the page when you log in. Here, you can customize your image that will be installed on the server. We will choose **Ubuntu** with the standard **$5/mo plan**. 

For the data center location both New York and San Francisco are about the same. We will go with San Francisco because we are hip and cool, but you are welcome to choose any location(no guarantees about latency though or hipness). The rest of the options you can ignore and we won't be dealing with those. 

Finally, give your droplet a name preferably something related to your project. Make sure you double check everything before you click `Create` and don't forget to apply your hard-earned discount code when you create the droplet! 

###Learning about our droplet
You may ask "What exactly is a Droplet?" Droplets are what DigitalOcean calls its virtual private servers. In this case, we will be using the server to host our [Flask](http://flask.pocoo.org/docs/) application.

###Logging onto your Server
After creating your droplet, you should have received an email with your credentials for root access. It should look something like this.
```
Droplet Name: test
IP Address: 45.55.67.66
Username: root
Password: 7083fcdb53d92feb
```
There you go! Open up a terminal and log in by:
```Bash
ssh root@45.55.67.66
...enter the password
```
You should receive a welcome message along with some information about the image on the server. The first time you log in, you will also receive a prompt that requires you to reset the root password for security reasons.

After you are done with the session, you can terminate the connection with:
```Bash
exit
```
or use ctrl+D