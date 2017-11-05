# Outline
In this tutorial, we're going to install apache2 on a raspberry pi, then use it to communicate with the databases that we have created for our sensors.

# Install apache2 and php
## Apache 2
To install apache2 just do the following :
```
sudo apt-get install apache2 
```
Now we need to change some directories privileges :
```
sudo chown -R pi:www-data /var/www/html/
sudo chmod -R 770 /var/www/html/
```
## PHP5
To install php just do the following :
```
sudo aptitude install php7.0
```

## MySQL

Simply do as follow :

```
# sudo apt-get install mysql-server 
```

## PHPMyAdmin

This is a webbased tool to manage mysql databases. So you better install it :

```
sudo aptitude install phpmyadmin
```
