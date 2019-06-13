NOTE: "${USER}" will automatically take your username. No need to change that. Just copy and paste.
```
cd /home/${USER}/
git clone https://github.com/DewGew/Domoticz-Google-Assistant
```
Rename default_config.py to config.py:
```
cd /home/${USER}/Domoticz-Google-Assistant
mv default_config.py config.py
```

Before first launch, Actions on Google and config.py must be modified properly.
```
PORT_NUMBER = 3030 -> port number for the Domoticz-Google-Assistant server

SMARTHOMEPROVIDERGOOGLECLIENTID = 'AxqqWpwYj4'                      # Client ID
SMARTHOMEPROVIDEGOOGLECLIENTSECRET = '0KUYN5ExD62QOsWCO8zoFSS_'     # Client secret
SMARTHOMEPROVIDERAPIKEY = 'zOzaSyBu5Y8W7EiHvO1eyPmOAtZRxM9GaLP_uLA' # Request Sync API

DOMOTICZ_URL='http://[DOMOTICZ_IP]:[PORT]'
U_NAME_DOMOTICZ = 'domoticz user name'
U_PASSWD_DOMOTICZ = 'domoticz user password'
DOMOTICZ_SWITCH_PROTECTION_PASSWD = '1234' # Only works with numbers as protection password in domoticz

#Oauth credentials -> required for app linking
U_NAME = 'username'
U_PASSWD = 'password'

#Additional nicknames, room hint and acknowledgement (Yes or No) for selected devices can be added:
DEVICE_CONFIG = {

    '135' : {                                     # Domoticz's idx of the device
            'nicknames' : ['Kitchen Blind One'],  # List of the nicknames
            'room' : 'Kitchen' ,                  # Room hint
            'ack' : True},                        # Acknowledgement for command execution
    '150' : {
            'nicknames' : ['Dining Room Light'],
            'room' : 'Dining Room' },
    '180' : {
            'nicknames' : ['Simon's Printer'],
            'room' : 'Simon',
            'ack' : False}          
}

SCENE_CONFIG = {
    '3' : {
            'nicknames' : ['Blinders'] },
    '5' : {
            'nicknames' : ['Test'] },    
}
```
[Next Setup Actions on Google](https://github.com/DewGew/Domoticz-Google-Assistant/wiki/Setup-Actions-on-Google)