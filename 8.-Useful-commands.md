### Voice commands
With `'ack' : True`:
>**User:** Turn on the dining room light.  
>**Google Assistant:** Turning on the dining room light. Are you sure?  
>**User:** Yes.  
>**Google Assistant:** Turning on the dining room light.

Security device:
>**User:** Set the security system to armed away.  
>**Google Assistant:** Can I have your security code?  
>**User**: 1234  
>**Google Assistant:** Ok, arming the security system to armed away.

>**User**: Is my security system armed?  
>**Google Assistant:** The security system is armed to armed away.

Speaker volume:
>**User**: Set volume on living room speaker to 50%  
>**Google Assistant:** Sure

>**User**: Turn up the volume on living room speaker?  
>**Google Assistant:** Alright (Volume increases with 1%)

When a device has low battery:
>**User**: Lock front door.  
>**Google Assistant:** The front door lock has low battery. Locking the front door.  

Stream front door camera to TV.
>**User**: Show front door camera on [Chromecast device name].  
>**Google**: Streaming front door camera on  [Chromecast device name].

Selector switch:
>**User:** Activate [Level Name] on living room light.  
>**Google Assistant:** Activates [Level Name] on living room light?

Timer (Domoticz above version 2020.1.11804 and dzVents script):
>**User:** Turn on living room light for 5 minutes.  
>**Google Assistant:** Turning on living room light for 5 minutes?  
>**User:** Stop timer for living room light.  
>**Google Assistant:** Updating living room timer? (Turn off light/switch manually)  

### Force devices sync
```
https://[YOUR REVERSE PROXY URL]/sync
```
### Force dzga server to restart
```
https://[YOUR REVERSE PROXY URL]/restart
```