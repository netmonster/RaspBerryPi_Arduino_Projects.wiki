# Installing SPI python communication tools for raspberry pi
This Tutorial summerises the installation process to make SPI communication using python on a raspberry pi.

First activate the SPI by using : 
```
#sudo raspi-config
```

Then select

Then update the repositories list:

```
#sudo apt-get update
``` 

Then if you dont have it already, install python 
2 or 3 :+1: 
``` 
#sudo apt-get install python-dev python3-dev 
``` 
 
Now download the library that will allow us to use the SPI on python
``` 
wget https://github.com/Gadgetoid/py-spidev/archive/master.zip
``` 

unzip the downloaded zip file :

``` 
unzip master.zip
``` 

Now go the the extracted folder 
``` 
cd py-spidev-master/
``` 

Install the library using :

``` 
python setupt.py install
``` 
For python3 do :

``` 
python3 setupt.py install
``` 



