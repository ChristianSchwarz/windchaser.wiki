ere you can find all you need to build your own outpost.

# Parts #


## Raspberry Pi ##
![http://www.raspberrypi.org/wp-content/uploads/2011/07/RaspiModelB-1024x902.png](http://www.raspberrypi.org/wp-content/uploads/2011/07/RaspiModelB-1024x902.png)

measures: 85.60mm x 56mm x 21mm
input voltage: DC 5V
input ampacity: 750mA
## Solar Charge Controller ##

![https://lh4.googleusercontent.com/-_jcJ16n-cbA/UMxli96UnTI/AAAAAAAAAHk/xtcV1smBPYE/s512/cmp12.png](https://lh4.googleusercontent.com/-_jcJ16n-cbA/UMxli96UnTI/AAAAAAAAAHk/xtcV1smBPYE/s512/cmp12.png)

  * type: CMP12
  * price: ~10€ (ebay)
  * measures: 103mm x 95mm x 40mm
  * output voltage: DC 12/24V (auto detection)
  * output ampacity: 10A
  * overload protection activates at 10,8 V or 21,6 V and recover at 11.8V or 23.6V
  * overcharging protection activates at 14V or 28V

connect 3g usb stick using sakis3g
```
sudo ./sakis3g connect ---console --pppd APN="internet" USBDRIVER="option" MODEM="19d2:0016"
```
