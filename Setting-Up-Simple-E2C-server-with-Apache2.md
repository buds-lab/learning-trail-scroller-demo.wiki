## Updating Existing Server

1. SHH into server, update and elevate privileges 

`chmod 400` your .pem key

`ssh -i "learningtrail.pem" ubuntu@ec2-3-0-180-236.ap-southeast-1.compute.amazonaws.com`

`sudo su` to get admin privilages

2. navigate to the git folder where this demo is

First go to  `/var/www/html`

Then navigate to the scroller app (i forgot the exact name so update this wiki when you know)

3. Run `git pull`. 

This will pull the latest master branch. Everything should already be updated


## Setting Up Server
1. Set up a basic e2c instance on AWS

2. SHH into server, update and elevate privileges 

`chmod 400` your .pem key

`ssh -i "learningtrail.pem" ubuntu@ec2-3-0-180-236.ap-southeast-1.compute.amazonaws.com`

`sudo apt-get update && sudo apt-get upgrade`

`sudo su`

3. get apache

`sudo apt-get install apache2`

From now, there should be a default `index.html` from apache at your domain link. If not, then there is something wrong with the domain name, or the server. That index file is located at `/var/www/html`

4. git clone repo into a directory of choice. `/var/www/html` is the default apache2 directory

5. Set apache2 config directory
 * go to `/etc/apache2/sites-available` and edit the `000-default.conf`. You can do this with `nano`
 * change the directory name from `/var/www/html` to the directory of your choice

6. Restart apache2 server
`systemctl restart apache2.service` if it doesn't work, checkout out this website as there are so many restart commands and one of them will work
https://www.cyberciti.biz/faq/star-stop-restart-apache2-webserver/

7. Check if your website is online. Sometimes you have to wait about 2min. If its not, get ready for some web debugging. Good luck

