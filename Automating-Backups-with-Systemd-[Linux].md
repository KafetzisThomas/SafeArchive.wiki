1. Create a new **service** file
    * **RPM-based systems**: `sudo nano /etc/systemd/system/safearchive_service.service`
    * **Debian-based systems**: `sudo nano /lib/systemd/system/safearchive_service.service`

2. Paste the following content, replacing placeholders:

```
[Unit]
Description=SafeArchive
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /path/to/automatic.py
Restart=on-failure
User=username
Group=users
StandardOutput=journal+console
StandardError=journal+console
SyslogIdentifier=my_python_service

[Install]
WantedBy=multi-user.target
```

Explanation of Placeholders:

* '**User**': Replace username with your user account.
* '**Group**': Replace with another group **(optional)**.
* '**/path/to/automatic.py**': Replace with the actual filepath of automatic.py (.../SafeArchive/CLI/automatic.py).

3. Reload systemd configuration
`sudo systemctl daemon-reload`

4. Start the service:
`sudo systemctl start safearchive_service.service`

5. Verify if the service is running:
`sudo systemctl status safearchive_service.service`

6. [Optional] Enable the service to start at boot:
`sudo systemctl enable safearchive_service.service`

### Additional Notes:
* To stop the service: `sudo systemctl stop safearchive_service.service`
* To disable automatic startup: `sudo systemctl disable safearchive_service.service`
* To remove the service file **(optional)**:
     * RPM: `sudo rm /etc/systemd/system/safearchive_service.service`
     * Debian: `sudo rm /lib/systemd/system/safearchive_service.service`