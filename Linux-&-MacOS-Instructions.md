1. Download the "Source Code (Zip)" folder from the latest release
2. Extract it into a folder somewhere
3. Right Click inside the CLI folder > Open in Terminal
4. Check python version. Run:

    * `python3 --version` (Python 3.6 or upper should run)

5. Check if pip is installed - Run:

    * `pip3 --version`
    * If not installed run: `sudo apt install python3-pip` (This is for Ubuntu/Debian-based distributions ONLY)

6. Install script dependencies. Run:

    `pip3 install -r requirements.txt`

8. Run the script:

    `python3 cli.py`

9. Remember if you want your backups to sync in your cloud, you will need to get an API key

    * Instructions can be found on this wiki page: [Obtaining API Key](https://github.com/KafetzisThomas/SafeArchive/wiki/Obtaining-API-Key)