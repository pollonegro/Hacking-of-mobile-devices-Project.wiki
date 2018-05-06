
### Why have I chosen android?

![Grafica dispositivos moviles](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/grafica.png)


# [Rubber Ducky / Badusb / arduino](https://hakshop.com/products/usb-rubber-ducky-deluxe)

The USB Rubber Ducky is a key injection tool disguised as a generic flash drive (USB pendrive). Computers recognize it as a normal keyboard and accept preprogrammed payloads at more than 1000 words per minute.
Payloads are created with a simple scripting language and can be used to run reverse shells, inject binaries, iterate pin codes by brute force and many other functions.
This is worth $ 45 + total shipping I think $ 60.
The same can be done with Arduino:

[Rubber ducky with Arduino for $ 3](https://seytonic.com/2016/11/04/3-usb-rubber-ducky/)

[Buy it on Aliexpress](https://es.aliexpress.com/store/product/Pro-Micro-ATmega32U4-5V-16MHz-Replace-ATmega328-For-Arduino-Pro-Mini-With-2-Row-Pin-Header/221555_32808519179.html?spm=a219c.search0104.3.2.122642955b2LhO&ws_ab_test=searchweb0_0,searchweb201602_2_10152_10151_10065_10344_10068_10342_10547_10343_10340_10548_10341_10696_10084_10083_10618_10307_10301_10303_5711215_10313_10059_10184_10534_10682_10681_10683_100031_10103_10624_10680_10623_443_10622_10621_10620,searchweb201603_6,ppcSwitch_5&algo_expid=4f14a2d3-999d-4fc6-abfa-3813c6ec1978-0&algo_pvid=4f14a2d3-999d-4fc6-abfa-3813c6ec1978&transAbTest=ae803_4&priceBeautifyAB=0)
[In Aliexpres ATmega32u3 "badusb"](https://es.aliexpress.com/wholesale?catId=0&initiative_id=SB_20180318235611&SearchText=badusb)

![Ruuber-ducky-bad-usb-pentest](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/rubber.png)


[Repositories "Arduino Rubberducky" on Github](https://github.com/search?utf8=%E2%9C%93&q=rubberducky+arduino&type=)
[Many tutorials on Youtube from Ruberducky with Arduino](https://www.youtube.com/results?search_query=rubber+ducky+arduino+)

### HOW DOES THIS WORK:

Web with Payloads Generated service, Encoder-Decoder and short list of user scripts:

![Duck Toolkit](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/rub1.png)

Payload Generation:
![Payload Generation](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/rub2.png)
![Payload Generation](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/rub3.png)

Encoder:
![Encoder](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/encoder.png)

Decoder:
![Decoder](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/decoder.png)


### VID generator and PID:
In the latest versions of the firmware, it is possible to change the VID and the PID which tells the operating system what the manufacturer is and the type of device.
This page allows you to generate a file that is placed on the SD card along with inject.bin and will change the way the operating system registers the device
For example, selecting Apple.Inc and Keyboard [ALPS] will cause the duckling to appear in the operating system as a legitimate Apple keyboard.
This list is regularly updated from http://www.linux-usb.org/usb.ids, which maintains a list of USB IDS.


![Vid Pid Generator](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/vidgen.png)

![Scripts](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/scripts.png)

## RESOURCES:

### Different firmware:
![firmwares](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/firm.png)
![firmwares](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/firm2.png)


### Payloads:

[Payloads of ha5darren on GitHub](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Payloads)

[Hak5 forum with payloads ..](https://forums.hak5.org/forum/56-usb-rubber-ducky/)

So far we have a "USB pendrive" that when connected, injects the preprogrammed code.


[Brute force to mobile pin code](https://forums.hak5.org/topic/28165-payload-android-brute-force-4-digit-pin/)

![Pin](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/pin.png)

With a 4-digit PIN and the default value of 5 attempts followed by a 30-second wait time, you get it in approximately 16.6 hours. (never get tired, bored or have to urinate). For 5 digits, it would take 166 hours. 10 digits in 1902.2 years.

# Man In The Middle (MITM - MITMap)

Original mitm attack (arp tables)	
![Original mitm attack (arp tables)](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/ap.jpg)
![Attack mitmAP (with ap)](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/ap.jpg)
![mitmap](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/mithap.png)

[MitmAP](https://github.com/xdavidhu/mitmAP) easily automates the process of creating an evil access point and can snoop data from any protocol such as HTTP, HTTPS or FTP, etc.


```console
Characteristics of MitmAP Python Script -
• SSLstrip2 (for HTTPS detection)
• Driftnet (to snort images)
• Tshark
• Access point with all functions, with configurable speed limit
• mitmproxy
• Wireshark (for packet capture)
• DNS Spoofing
• Save results in the file
```

### Install:

`git clone https://github.com/xdavidhu/mitmAP`

![install mitmap](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/mi.png)

```console
(Y) - Install (it does it the first time) / Update dependencies.
While looking for the name of the wifi interface to use it as ap "wlan0" and eth0 is the interface from which we are getting Internet.
```

![https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/iw.png](iwconfig)

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/ssl.png)

```console
The process will start automatically and will instantly create a fake AP called "mitmAP" that we will complete in the previous screen capture and we will automatically obtain access to the Internet from the eth0 interface with the help of the bridge tools.
```

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/1.png)
```console
Two more windows will open automatically, DRIFTNET (to snort images) and WIRESHARK (to snort passwords).
Password of an FTP session in plain text format:
```
![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/2.png)

```console
URLSNARF (for URL tracking), MAILSNARF (for mail tracking) and DSNIFF (for detecting more than 25 protocols) can be used.
```


# 4 - Kali Android pentesting device

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/kali.png)

Android with ith TWRP Recovery Installed.
Download your prefered and compatible build, i use minimal and Flash it.


### A - Install & Setup


```console
- Flash with Odin DU rom
- Flash from revovery gapps
- Flash from revovery NetHunter
- Install Android Apps (Must be activated Unknow Sources)
- Initial boot and setup
```

### B - Kali Linux NetHunter

NetHunter supports Wireless 802.11 frame injection, one-click MANA Evil Access Point setups, HID keyboard (Teensy like attacks), as well as BadUSB MITM attacks

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/nethunter.png)


### C - Other Tools

![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/apps1.png)
![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/apps2.png)
![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/apps3.png)
![](https://github.com/pollonegro/Hacking-of-mobile-devices-Project/blob/master/img/apps4.png)


