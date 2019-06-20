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

Before first launch, [Actions on Google](https://github.com/DewGew/Domoticz-Google-Assistant/wiki/Setup-Actions-on-Google) and config.py must be modified properly.
```
PORT_NUMBER = 3030 -> port number for the Domoticz-Google-Assistant server

SMARTHOMEPROVIDERGOOGLECLIENTID = 'AxqqWpwYj4'                      # Client ID
SMARTHOMEPROVIDEGOOGLECLIENTSECRET = '0KUYN5ExD62QOsWCO8zoFSS_'     # Client secret
SMARTHOMEPROVIDERAPIKEY = 'zOzaSyBu5Y8W7EiHvO1eyPmOAtZRxM9GaLP_uLA' # Request Sync API

#Oauth credentials -> required for app linking
U_NAME = 'oauth_username'
U_PASSWD = 'oauth_password'

DOMOTICZ_URL='http://[DOMOTICZ_IP]:[PORT]'
U_NAME_DOMOTICZ = 'domoticz_username'
U_PASSWD_DOMOTICZ = 'domoticz_password'
#Idx of Room plan. 0 is all devices.
DOMOTICZ_ROOMPLAN = '0'
# Set to 'DOMOTICZ_SWITCH_PROTECTION_PASSWD = False' if ask for pin function is not needed
DOMOTICZ_SWITCH_PROTECTION_PASSWD = '1234' # Only works with numbers as protection password in domoticz
```
[Next Setup Actions on Google](https://github.com/DewGew/Domoticz-Google-Assistant/wiki/Setup-Actions-on-Google)