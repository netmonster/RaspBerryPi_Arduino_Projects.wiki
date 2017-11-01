# Introduction

In this page, we exaplain how to prepare a raspberry pi to be used along with the NRF24L01+ RF module.


## Setup SPI on the raspberry

Before installing the needed libraries for NRF24L01+, check my tutorial about installing and activating the SPI on the Raspberry pi


## Setup the NRF24L01+ Library

There is a nice python library to use the NRF24L01+ module. Download it : 
```
wget https://www.github.com/BLavery/lib_nrf24
```
Then unzip the downloaded archive.

You can find a file called lib_nrf24.py that we can use as our library to write python scripts to communicate with other nodes using the NRF24L01+ module.
# Connect the Raspberry pi to the NRF24L01+

The following image presents how the raspberry pi should be connected to the NRF24L01+ Module.
Be sure to verify the connection position that can vary from a model to another. 
![RaspmBerry pi Setup](https://github.com/netmonster/RaspBerryPi_Arduino_Projects/blob/master/misc/SetupNRF24L01%2B_rpi.png)
