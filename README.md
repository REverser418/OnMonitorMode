#!/bin/bash

echo "on or off"

read switch
if [ "$switch" == "on" ];
then  
  echo "---------------"
  echo "turning on ..."
  echo "---------------"
  sudo ifconfig wlan0 down 
  sudo iwconfig wlan0 mode monitor
  sudo ifconfig wlan0 up

elif [ "$switch" == "off" ];
then
  echo "---------------"
  echo "turning off ..."
  echo "---------------"
  sudo ifconfig wlan0 down 
  sudo iwconfig wlan0 mode managed
  sudo ifconfig wlan0 up

else 
  echo "err"
fi

iwconfig
```
