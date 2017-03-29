## Getting a Domain
Assuming you have a [Github Education Pack](https://education.github.com/pack) then you probably have a university email and as such can get a free \*.me website from [namecheap](https://nc.me/). The hardest part about this process is deciding what to call your website. We spent far more time than we should have coming up with silly names and getting names that we will probably never use. Once you've settled on a name just add it to your cart and checkout. It should come out to be free and then you can manage your domains from your account page. 

## Adding the Nameservers
Under dashboard you should see a list of domains that you own. Select manage under the one that you wish to use for this project then scroll down to the section labeled **Nameservers**. Click on Namecheap BasicDNS and scroll down to Custom DNS. Next add `ns1.digitalocean.com`, `ns2.digitalocean.com`, and `ns3.digitalocean.com` as name servers underneath then save.

## Redirecting your IP
However, on the DigitalOcean side of things you will need to login and edit some configurations. First click on `Networking` on the navigation bar. Then enter your domain name and the ip of your droplet. Finish up with `Create Record`. Let the DNS server update for at least ten minutes and visit your site!

