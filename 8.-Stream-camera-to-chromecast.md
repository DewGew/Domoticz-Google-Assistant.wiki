Stream security camera to chromecast. Supports hls, dash, smooth streaming, Progressive MP4 urls. More info: https://developers.google.com/actions/smarthome/traits/camerastream#video-formats. You need a to convert your video url to one of above. Try with ffmpeg or with a surveillance software system. Try out http://shinobi.video.  
In domoticz you need to attach a switch to your camera (create a switch then in Settings/Camera, add the switch to the camera)

In config.py:
```
CAMERA_STREAM = True

DOMOTICZ_IDX_CAMERAURL = {
    '396' : 'https://content.jwplatform.com/manifests/yp34SRmf.m3u8', 
    '392' : 'http://user:password@192.168.1.102:8080/mp4/cctv/camera2/s.mp4',
    }
```