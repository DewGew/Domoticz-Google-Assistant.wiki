In beta its possible to send voice notification when doorbell rings or smoke is detected. Using custom http action or a dzVents script.

### Custom Http notification
In Domoticz – under Settings>Notifications:
* For http - Put the URL: https://[yourdzga]//notification 
* In the POST data box put: #MESSAGE and ensure Content-Type is application/json
* In the HEADER data box put: Authorization: Bearer  [YOURAUTHTOKEN]  
_You can find your authToken in dzga settings under Dzga Settings_

In notifications settings for the device:
* Custom message put: entity_id|$value (_eg. `Light123|$value`_)  
  _You can find entity_id in dzga settings in devices tab_
* Enable the http toggle
* In Google home app, sync your devices, then select the doorbell or the smokedetector device, enable notifications.  
 _Make sure it's in your Google 'Home'_

### dzVents script
```lua
local idx = 123
local url = '192.168.1.123:3030'
local token = 'YOURCOOLTOKEN'  --You can find your authToken in dzga settings under Dzga Settings
local entityId = 'Doorbell123' --You can find entity_id in dzga settings in devices tab

return {
	on = {
		devices = {idx}
	},
	execute = function(domoticz, item)
	    
        domoticz.log(dev, domoticz.LOG_INFO)

		if (item.active) then
            domoticz.openURL({
				url = 'https://'..url..'/notification',
				method = 'POST',
				headers = {
				    Authorization = 'Bearer '..token
				    },
				postData = entityId ..'|'..item.state
				    
			})
			domoticz.log('Funkar det? .', domoticz.LOG_INFO)
		end

	end
}
```