### Checking beta

```
cd /home/$USER/Domoticz-Google-Assistant
git reset --hard
git pull
git checkout beta
```
Install pip requirements
```
cd /home/$USER/Domoticz-Google-Assistant
source env/bin/activate
pip install -r requirements/pip-requirements.txt
```
Last restart Domoticz-Google-Assistant