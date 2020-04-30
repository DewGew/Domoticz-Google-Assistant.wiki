### Checking beta

```
cd /home/$USER/Domoticz-Google-Assistant
git reset --hard
git pull
git checkout beta
```
Install pip requirements
```
cd /home/$USER
source Domoticz-Google-Assistant/env/bin/activate
pip install -r Domoticz-Google-Assistant/requirements/pip-requirements.txt
```
Last restart Domoticz-Google-Assistant

`sudo systemctl restart dzga`