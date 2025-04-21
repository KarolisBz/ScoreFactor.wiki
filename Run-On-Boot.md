## Example Code to run on boot
* To run on boot you need to create a service e.g. scorefactor.service
* The current code needs root permissions to run

### Guide
1. Create a systemd Service File
```
sudo nano /etc/systemd/system/scorefactor.service
```

2. Create custom .service code
```
[Unit]
Description=My Application
After=network.target

[Service]
# Start pigpiod before running the main application
ExecStart=/usr/bin/sudo /home/A3/pi-controller/build/run --led-slowdown-gpio=2
StandardOutput=syslog
StandardError=syslog
User=root
Group=root
WorkingDirectory=/home/A3/pi-controller
Restart=no

[Install]
WantedBy=multi-user.target
```

3. Reboot Device

### Debugging
* To check status of service
```
sudo systemctl status scorefactor
```

* view service logs
```
sudo journalctl -u scorefactor
```
