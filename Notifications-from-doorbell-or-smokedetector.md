In beta its possible to send voice notification when doorbell rings or smoke is detected.

In Domoticz – under Settings>Notifications:
* For http - Put the URL: https://[yourdzga]//notification 
* In the POST data box put: #MESSAGE and ensure Content-Type is application/json
* In the HEADER data box put: Authorization: Bearer  [YOURAUTHTOKEN]  
_You can find your authToken in dzga settings under Advanced Settings_

In notifications settings for the device:
* Custom message put: entity_id|$value (_eg. `Light123|$value`_)  
  _You can find entity_id in dzga settings in devices tab_
* Enable the http toggle
* In Google home app, sync your devices, then select the doorbell or the smokedetector device, enable notifications.  
 _Make sure it's in your Google 'Home'_