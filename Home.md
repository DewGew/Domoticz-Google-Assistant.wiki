### Welcome to the Domoticz-Google-Assistant wiki!
Standalone implementation. It means that you can put this server wherever you want, even on another machine. You need to setup a project in Actions on Google Console. You find instructions below.

Based on Pawcio's script at [domoticz forum](https://www.domoticz.com/forum/viewtopic.php?f=69&t=27244) and the [home assistant implementation](https://github.com/home-assistant/home-assistant/tree/dev/homeassistant/components/google_assistant)

Required:
- Public IP
- python >= 3.5
- reverse proxy for establishing secure connection (Domoticz-Google-Assistant itself provides currently only unsecure one - http only)

Domoticz-Google-Assistant delivers: 
- the oauth authorization and smarthome endpoint for the google assistant
- Two-factor authentication pin for domoticz protected devices (works best with english language)
- Acknowledgement with Yes or No. (works best with english language)
- Arm Disarm Securitypanel (works best with english language)
- On/Off, Brightness, Thermostat, Color Settings, speaker volume, Lock/Unlock, Scene and Open/Close
- Stream surveillance camera to chromecast

Please feel free to modify it, extend and improve

[Next Installation](https://github.com/DewGew/Domoticz-Google-Assistant/wiki/1.-Installation)