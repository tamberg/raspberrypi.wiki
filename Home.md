# @tamberg's Raspberry Pi Wiki
Build IoT projects with Raspberry Pi, Arduino and Node.js
## Setup
### IMG to SD card
https://www.raspberrypi.org/downloads/raspbian/ > Download [Jessie Lite](https://downloads.raspberrypi.org/raspbian_lite_latest) > Unzip IMG

Download a tool (file copy won't work) to burn the IMG to a SD card
- https://etcher.io/ (MacOS, Windows, Linux)
- https://github.com/RayViljoen/Raspberry-PI-SD-Installer-OS-X (Mac OSX, /dev/disk2s1)
- https://fedoraproject.org/wiki/Fedora_ARM_Installer#Download_.26_Install_-_1.1.1-8 (Windows)

Then, add a (empty) file called `ssh` to the `boot` partition of the SD card, to [enable SSH](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)

    $ cd /Volumes/boot
    $ touch ssh

And, to enable [access via USB, for the Zero](https://www.thepolyglotdeveloper.com/2016/06/connect-raspberry-pi-zero-usb-cable-ssh/) append `dtoverlay=dwc2` to `config.txt` with

    $ nano config.txt
    $ cat config.txt
    …
    dtoverlay=dwc2

Also for access via USB, add `modules-load=dwc2,g_ether` after `rootwait` in `cmdline.txt`

    $ nano cmdline.txt
    $ cat cmdline.txt
    … rootwait modules-load=dwc2,g_ether …

### Find your Pi
With _ifconfig_ (or _ipconfig_ on Windows)

    $ ifconfig
    en0: flags…
        ether…
        inet6…
        inet 192.168.0.23
        …

And [nmap](https://nmap.org/download.html), using your local IP

    $ nmap 192.168.0.0-255 -p22
    Nmap scan report for 192.168.0.42
    …
    22/tcp open  ssh

Or, to find your Pi Zero via USB (if Internet Sharing is enabled), type

    $ dns-sd -G v4 raspberrypi.local

### Access your Pi
With _ssh_ (or [PuTTY](http://www.putty.org/) on Windows), default password _raspberry_

    $ ssh pi@192.168.0.42

Or, via USB, if there's only one Pi

    $ ssh pi@raspberrypi.local

Or [via FTDI Serial](http://makezine.com/2014/02/28/talking-to-the-raspberry-pis-serial-console-with-an-ftdi-breakout-board/) (up to Pi 2, or with [this fix for Pi 3](http://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3/)).
<pre>
    3V3 (!), Pin 6 = GND, 8 = TX, 10 = RX

    $ sudo nano /boot/config.txt
    enable_uart=1
    core_freq=250

    $ screen /dev/tty.u<TAB> 9600
    $ stty sane
</pre>
### Remotely access your Pi
https://yaler.net/raspberrypi
### Configure Wi-Fi
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

Open the Wi-Fi config

    $ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

Then set the Wi-Fi credentials

    country=UK
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
        ssid="WIFI_SSID"
        psk="WIFI_PASS"
        key_mgmt=WPA-PSK
    }

Consider using the hashed version of psk, see output of

    $ sudo wpa_passphrase 'WIFI_SSID' 'WIFI_PASS'

For setup, create the same file [on the boot partition of the SD card](http://raspberrypi.stackexchange.com/questions/10251/prepare-sd-card-for-wifi-on-headless-pi) ([on Stretch](https://www.raspberrypi.org/forums/viewtopic.php?t=191252))

    wpa_supplicant.conf

### Configure 3G with [Hologram Nova](https://hologram.io/start)
    $ sudo apt-get update
    $ sudo apt-get remove python-pip
    $ sudo apt-get install python-setuptools
    $ sudo easy_install pip
    $ curl -L hologram.io/python-install | bash
    $ sudo hologram modem connect

Then open _rc.local_ with

    $ sudo nano /etc/rc.local

and add the line

    sudo hologram modem connect

if you dare, also add

    dtoverlay=pi3-disable-wifi

to the file _boot/config.txt_

### Configure 3G PPP with [Twilio Wireless](https://www.twilio.com/console/wireless)

Based on Twilio's [README](https://github.com/twilio/wireless-ppp-scripts) and [Quickstart](https://www.twilio.com/docs/wireless/quickstart/raspberry-pi-headless-usb-modem), tested with a [Hologram Nova](https://hologram.io/nova/) USB modem. Type

    $ sudo apt-get update
    $ sudo apt-get install ppp usb-modeswitch
    $ sudo wget -O /etc/chatscripts/twilio https://raw.githubusercontent.com/twilio/wireless-ppp-scripts/master/chatscripts/twilio
    $ sudo wget -O /etc/ppp/peers/twilio https://raw.githubusercontent.com/twilio/wireless-ppp-scripts/master/peers/twilio

Now open the _twilio_ peers file with

    $ sudo nano /etc/ppp/peers/twilio
    
and change _/dev/ttyUSB0_ to

    /dev/ttyACM0

Then open _rc.local_ with

    $ sudo nano /etc/rc.local

and add the line

    sudo pon twilio

### Copy files to your Pi
With _scp_ (or [WinSCP](http://winscp.net/eng/download.php) on Windows)
### Install Node.js
    $ apt-get install node
    $ apt-get install npm

or

    https://www.instructables.com/id/Install-Nodejs-and-Npm-on-Raspberry-Pi/

### Learn more
https://learn.adafruit.com/series/learn-raspberry-pi
## Sensors
### GPIOs
To read and write GPIO pins, try the [rpi-gpio](https://www.npmjs.com/package/rpi-gpio) or the [gpio-stream](https://nodejs.org/api/stream.html) module 

For details on which pin does what, see http://pinout.xyz/pinout

    $ npm install rpi-gpio

Or

    $ npm install gpio-stream

**Note:** _rpi-gpio_ requires _sudo_

### Digital input
    var gpio = require('rpi-gpio');

    gpio.setMode(gpio.MODE_BCM);
    gpio.setup(23, gpio.DIR_IN, gpio.EDGE_BOTH);
    gpio.on('change', function(pin, value) {
            console.log('pin ' + pin + ': ' + value);
    });
    console.log('listening to pin 23...');

Or

    var GpioStream = require('gpio-stream'),
        button = GpioStream.readable(23);

    button.on('data', (chunk) => {
        console.log('pin 23: ' + chunk);
    });
    console.log('listening to pin 23...');

### Digital output
    var gpio = require('rpi-gpio');
 
    gpio.setup(7, gpio.DIR_OUT, writeOutput);
 
    function writeOutput() {
        gpio.write(7, true, function(err) {});
    }
### Analog input via Arduino Uno
(To wire e.g. an LDR to the Arduino, pin A0, see [this Arduino tutorial](http://www.tamberg.org/chopen/2015/IoTPrototyping.pdf), p.28)

[Arduino IDE](https://www.arduino.cc/en/Main/Software) > Examples > Basics > AnalogReadSerial, Upload

Connect the Arduino to the Raspberry Pi via USB

On the Raspberry Pi, check the output with

    $ cat /dev/ttyACM0

In Node.js, to read the serial port, try the [serialport](https://www.npmjs.com/package/serialport) library

    $ npm install serialport

E.g.

    var SerialPort = require('serialport');

    var port = new SerialPort('/dev/ttyACM0', {
        parser: SerialPort.parsers.readline('\n')
    });

    port.on('data', function (data) {
        console.log(data);
    });

**Also works for**
* http://bildr.org/2011/04/sensing-orientation-with-the-adxl335-arduino/ (Accelerometer)

## Sending data to the cloud
Raspberry Pi as a client
### ThingSpeak
https://thingspeak.com/
* POST http://api.thingspeak.com/update?key=WRITE_API_KEY&field1=42
* GET http://api.thingspeak.com/channels/CHANNEL_ID/feed.json?key=READ_API_KEY 
* E.g. https://bitbucket.org/tamberg/iotworkshop/src/tip/Bash/thingspeak-cputemp/

### Dweet.io
http://dweet.io/
* POST|GET https://dweet.io/dweet/for/THING_NAME?name=value
* POST|GET https://dweet.io/dweet/for/THING_NAME?name=value&name2=value2
* GET https://dweet.io/get/latest/dweet/for/THING_NAME

## Serving data from the Raspberry Pi
Raspberry Pi as a server
### Web server
https://bitbucket.org/tamberg/iotworkshop/raw/tip/NodeJS/pin23-web-service.js
https://bitbucket.org/tamberg/iotworkshop/raw/tip/NodeJS/http-logger.js
https://docs.nodejitsu.com/articles/HTTP/servers/
### WebSocket server
https://yaler.net/nodejs-websocket-server
## Visualising data
### Freeboard.io dashboard
https://freeboard.io/
### Google charts, gauges, etc.
https://developers.google.com/chart/
* https://google-developers.appspot.com/chart/interactive/docs/gallery
* https://developers.google.com/chart/image/docs/chart_playground (old Chart API)

### Plot.ly
http://plot.ly/
* https://github.com/plotly/raspberrypi
* https://github.com/plotly/plotly-nodejs
* http://makezine.com/2014/01/21/streaming-data-with-plotly/
* https://bitbucket.org/tamberg/iotworkshop/raw/tip/NodeJS/plotly-serial-stream.js
* https://bitbucket.org/tamberg/iotworkshop/raw/tip/NodeJS/plotly-serial-multistream.js

Arduino example to use with _plotly-serial-multistream.js_

    void  setup ()  { 
        Serial.begin(9600); 
    }

    void  loop  ()  {
        Serial.print(analogRead(A0));
        Serial.print(',');
        Serial.print(analogRead(A1));
        Serial.print(',');
        Serial.print(analogRead(A2));
        Serial.println();
        delay(100);
    }

## Troubleshooting
### Syslog
    $ cat /var/log/syslog

### Linux version
    $ uname -a
    $ cat /etc/os-release 

### Hardware [revision](https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/README.md)
    $ cat /proc/cpuinfo

### MAC address
    $ hwaddr=$(cat /sys/class/net/eth0/address | sed 's/:/-/g')
    $ echo $hwaddr

### Undo [soft blocking](https://askubuntu.com/questions/62166/siocsifflags-operation-not-possible-due-to-rf-kill#62167) if wlan0 missing
    $ sudo rfkill list
    $ sudo rfkill unblock wifi