28 September 2017

Had some problems getting dvr-recover to work with windows 10

This is my procedure that is known to work

Found an old PC with IDE cable and installed Ubuntu desktop 12.04

Make sure your PC is connected to your network and enable openssh-server

Either use command line on the Ubuntu server or make remote connection with putty 

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install openssh-server`

Check which drives are connected

`sudo fdisk -l`










