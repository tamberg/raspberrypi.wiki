Welcome to @tamberg's Raspberry Pi Wiki
## IMG to SD Card
https://www.raspberrypi.org/downloads/raspbian/ > Download [Jessie Lite](https://downloads.raspberrypi.org/raspbian_lite_latest) > Unzip IMG

https://github.com/RayViljoen/Raspberry-PI-SD-Installer-OS-X (Mac OSX, /dev/disk2s1)
https://fedoraproject.org/wiki/Fedora_ARM_Installer#Download_.26_Install_-_1.1.1-8 (Windows)
## Find your Pi
With _ifconfig_ (or _ipconfig_ on Windows) and [nmap](https://nmap.org/download.html), using your local IP

    $ ifconfig
    en0: flags…
        ether…
        inet6…
        inet 192.168.0.…
        …

    $ nmap 192.168.0.0-255 -p22
## Wi-Fi
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
## More
https://learn.adafruit.com/series/learn-raspberry-pi