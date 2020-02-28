### Docker on Ubuntu/Raspberry Pi

**[Docker compose](https://docs.docker.com/compose/install/) is required**

Just open a terminal window and execute this command.
```
cd /home/${USER}
git clone https://github.com/DewGew/Domoticz-Google-Assistant
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml up -d
```
After a few min dzga UI is reachable.

Start/stop Domoticz-Google-Assistant docker server:

```
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml start
docker-compose -f /home/${USER}/Domoticz-Google-Assistant/docker-compose.yaml stop
```
Docker container will read the config files in /home/${USER}/Domoticz-Google-Assistant/config folder

## Docker on synology

SSH onto your synology & login as user
```bash
cd /volume1/${USER}/
git clone https://github.com/DewGew/Domoticz-Google-Assistant
```
Edit docker-compose.yaml:
```
sudo nano /volume1/${USER}/Domoticz-Google-Assistant/docker-compose.yaml:
```
and change this:
```pyhthon
- /home/${USER}/Domoticz-Google-Assistant/config:/dzGA/config
```
to:
```pyhthon
- /volume1/${USER}/Domoticz-Google-Assistant/config:/dzGA/config
```
Start Domoticz-Google-Assistant docker server
```
docker-compose -f /volume1/${USER}/Domoticz-Google-Assistant/docker-compose.yaml up -d
```
Start/stop Domoticz-Google-Assistant docker server:
```
docker-compose -f /volume1/${USER}/Domoticz-Google-Assistant/docker-compose.yaml start
docker-compose -f /volume1/${USER}/Domoticz-Google-Assistant/docker-compose.yaml stop
```
Docker container will read the config files in /volume1/${USER}/Domoticz-Google-Assistant/Config folder

## docker-compose.yaml
```
version: '3'
services:
  dz-googleassistant:
    image: dewgew/domoticz-google-assistant
    container_name: domoticz-google-assistant
    environment:
      - PUID=1010
      - PGID=1010
    ports:
      - 3030:3030
    volumes:
      - /home/${USER}/Domoticz-Google-Assistant/config:/dzGA/config
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
```