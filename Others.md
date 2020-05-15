### Checking beta

```bash
cd /home/$USER/Domoticz-Google-Assistant
git reset --hard
git pull
git checkout beta
```
Install pip requirements
```bash
cd /home/$USER
source Domoticz-Google-Assistant/env/bin/activate
pip install -r Domoticz-Google-Assistant/requirements/pip-requirements.txt
```
Last restart Domoticz-Google-Assistant

`sudo systemctl restart dzga`

### Monit(dzga beta)

Configuration to check dzga process in monit
 
Example:
```bash
check process dzga  with pidfile /var/run/dzga.pid
  start program = "bin/systemctl start dzga" with timeout 60 seconds
  stop program = "bin/systemctl stop dzga"
  if failed host 127.0.0.1 port 3030 with timeout 30 seconds for 5 cycles then restart
  if 5 restarts within 5 cycles then timeout
```