<img src="https://raw.githubusercontent.com/DewGew/Domoticz-Google-Assistant/master/dzga.png" alt="drawing" width="480"/>

### Welcome to the Domoticz-Google-Assistant wiki!

Standalone implementation. It means that you can put this server wherever you want, even on another machine. You need to setup a project in Actions on Google Console. You find instructions below.

Based on Pawcio's script at [domoticz forum](https://www.domoticz.com/forum/viewtopic.php?f=69&t=27244)

Required:
- public url
- python >= 3.5
- Make local deployment available trough HTTPS with valid certificate with one below:
    - SSL with own domain or dynamic DNS, require ssl key and ssl certficate
    - Use ngrok for a secure SSL tunnel with valid public HTTPS URL
    - Configure [reverse proxy](Nginx-reverse-proxy) with valid certificate using Let's Encrypt

Please feel free to modify it, extend and improve


* [Installation](1.-Installation)
* [Configuration](2.-Configuration)
* [Setup Actions on Google](3.-Setup-Actions-on-Google)
* [Connect to Google home](4.-Connect-smart-home-devices-to-your-Google-Home-device)
* [Share devices](5.-Share-devices)
* [Update](6.-Update)
* [Stream Camera to chromecast](7.-Stream-camera-to-chromecast)
* [Useful commands](8.-Useful-commands)
* [Run Domoticz-Google-Assistant as service](9.-Run-as-service-for-autorun-at-startup)
* [Domoticz-Google-Assistant with Docker](DZGA-with-Docker)
* [NGINX reverse proxy](Nginx-reverse-proxy)
