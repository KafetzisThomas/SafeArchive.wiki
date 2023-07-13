# What is SafeArchive

Allows you to backup your essential local files (+cloud support) quickly and schedule past backup deletions to optimize storage space.

# Features

* Zip (backup) source path files to destination path
    * Compression method: ZIP_DEFLATED
    * allowZip64 is set to True (this parameter use the ZIP64 extensions when the zip file is larger than 4gb)
    * Compresslevel is set to 9 (its sometimes really slow when source path files are too large, saves storage space)
* Set expiry date for old backups
* Get backup size
* Added cloud support (Google Drive)
* Separate backup process from the main one (GUI) by creating a new thread to prevent script crash
* Add system tray icon to hide the main window instead of terminating it when clicking the X button upper-right. Specifically, a taskbar icon appears with options to backup your files from anywhere without opening the GUI window, open the GUI window and exit the script
* Restore past backups to their original location
* Pop up system notifications when backup process completes, selected backup restored successfully, drive or cloud storage is running out, and drive hasn't reconnected for too long.

# Install Instructions:

* [Linux & MacOS Instructions](https://github.com/KafetzisThomas/SafeArchive/wiki/Linux-&-MacOS-Instructions)
* Windows (N/A - the exe doesn't require install)

# Key Articles:

* ### [Optional: API Key / Google Cloud Project Setup Instructions](https://github.com/KafetzisThomas/SafeArchive/wiki/Obtaining-API-Key)
