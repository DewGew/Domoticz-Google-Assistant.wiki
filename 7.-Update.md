To update using install script:
```bash
bash <(curl -s https://raw.githubusercontent.com/DewGew/dzga-installer/master/install.sh)
```
Manual Update:
```bash
cd /home/${USER}/Domoticz-Google-Assistant/
git pull
```
If needed, restart service:
```bash
sudo systemctl restart dzga.service
```
