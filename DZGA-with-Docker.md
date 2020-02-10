## Docker on Ubuntu/Raspberry Pi
**Docker-compose is required**

Just open a terminal window and execute this command.
```
cd /home/${USER}
git clone https://github.com/DewGew/Domoticz-Google-Assistant
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml up -d
```
Start/stop Domoticz-Google-Assistant docker server:

```
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml start
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml stop
```