1. Create a new service file
    * RPM-based systems:
      sudo nano /etc/systemd/system/my_backup_service.service

    * Debian-based systems:
      sudo nano /lib/systemd/system/my_backup_service.service

2. Paste the following content, replacing placeholders:

[Unit]
Description=My Backup Script Service
After=multi-user.target

[Service]
Type=simple
User=your_username  # Replace with your actual username
Group=your_group   # Replace with your group if needed
WorkingDirectory=/path/to/your/script/directory  # Replace with script location
ExecStart=/usr/bin/python3 /path/to/your/script.py
Restart=on-failure
StandardOutput=journal+console
StandardError=journal+console
SyslogIdentifier=my_backup_service

[Install]
WantedBy=multi-user.target

Explanation of Placeholders:

your_username: Replace with the username that should run the script.
your_group: Replace with the group that should run the script if needed (optional).
/path/to/your/script/directory: Replace with the directory containing your backup script.
/path/to/your/script.py: Replace with the actual filename of your backup script.

3. Reload systemd configuration
sudo systemctl daemon-reload

4. Start the service:
sudo systemctl start my_backup_service.service

5. Verify if the service is running:
sudo systemctl status my_backup_service.service

6. [Optional] Enable the service to start at boot:
sudo systemctl enable my_backup_service.service

# Additional Notes:
To stop the service: sudo systemctl stop my_backup_service.service
To disable automatic startup: sudo systemctl disable my_backup_service.service
To remove the service file (optional):
RPM: sudo rm /etc/systemd/system/my_backup_service.service
Debian: sudo rm /lib/systemd/system/my_backup_service.service

