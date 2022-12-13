In beta its possible to send voice notification when doorbell rings.

In Domoticz – under Settings>Notifications:
* For http - Put the URL: https://[yourdzga]//notification 
* In the POST data box put: #MESSAGE and ensure Content-Type is application/json
* In the HEADER data box put: Authorization: Bearer  [YOURAUTHTOKEN]  
_You can find your authToken in dzga settings under Advanced Settings_

If needed goto to your doorbell device (if not entity id is DoorbelXXX). In description put:

`<voicecontrol>`
`devicetype = Doorbell`
`</voicecontrol>`

* under notifications put: entity_id|$value – eg. `Light123|$value`  
  _You can find entity_id in dzga settings in devices tab_
* enable the http toggle (disable the rest)
* In Google home app, sync your devices, then select the new doorbell device, enable notifications and make sure it's in your Google 'Home'