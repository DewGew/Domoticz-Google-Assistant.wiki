Open terminal or putty.
```
cd /etc/systemd/system/
sudo nano dzga.service
```
Add this in nano:
```

[Unit]
Description=Domoticz-Google-Assistant Service
After=multi-user.target
Conflicts=getty@tty1.service

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/${USER}/Domoticz-Google-Assistant/
StandardInput=tty-force

[Install]
WantedBy=multi-user.target
```
Then ctrl-x save and close.
Enable service:
```
 sudo systemctl enable dzga.service
 sudo systemctl start dzga.service
```