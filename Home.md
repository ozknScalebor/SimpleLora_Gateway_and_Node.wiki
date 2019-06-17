# SİMLPE LORA GATEWAY AND NODE

## 1. Introduction

This page describes our low-cost simple LoRa gateway based on a Raspberry PI and Lora node based on a Ardunio nano. The gateway can receive messages from any LoRa device. This project is simple communication with lora. Ardunio Nodes send to temparature and humidity values to gateway. I used RadioHead library on ardunio and added to SHT21 communication codes. 


## 2. Hardware 

* Raspberry pi 2/3 
* HopeRF RFM95W buy-Link https://bit.ly/2QnZxY8 
* SHT21 Temperature and Humidity Sensor buy-Link https://bit.ly/2JDVvKZ
* Arduino Nano v2 breakout, 2 layer board of 30x81mm https://bit.ly/2X7UY72 
* RFM95 breakout, 2 layer board of 29x37mm https://bit.ly/2JHp2TL 


## 3. Software

### Ardunio Software
Ardunio program uses RadioHead library for lora and communicate I2C with SHT21 temperature and humidity sensor.
This code uses some defines.

#define RF95_FREQ 865.2
If you want to change freq, you must change gateway too.

// So called LoRa mode 1 (BW125, CR45, SF12) with CRC on
RH_RF95::ModemConfig my_Bw125Cr45Sf4096 = {0x72, 0xc4, 0x0C};
Lora mode 1 settings

// CHANGE HERE THE NODE ADDRESS
#define node_addr 1
Node address
And in code delay time is 10sn. If you want to change time delay, edit delay time in loop code.

***You must install RadioHead and SHT21 library to Ardunio IDE. Copy “library” folder to your ardunio library folder (my documents/Ardunio/Library)***

Download Ardunio lora node code:
https://github.com/ozknScalebor/SimpleLora_Gateway_and_Node/tree/master/Ardunio_Node

### Gateway Software
First, download rasbian last version and install on Raspberry pi.
https://www.raspberrypi.org/downloads/raspbian/

Update your raspberry:

`sudo apt-get update`
`sudo apt-get -y dist-upgrade`


and clone repostory:

`git clone https://github.com/ozknScalebor/SimpleLora_Gateway_and_Node.git`


after download;

`cd SimpleLora_Gateway_and_Node`

`cd Lora_Gateway`

`make clean`

`make lora_gateway_pi2`



and run gateway program:

`sudo ./lora_gateway --mode 1 --freq 865.2`

You can change lora mode and freq. with parameters
Terminal screen, running gateway and node