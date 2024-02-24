# [Option 1] Setting Up Google Drive

To sync your backups to your Google Drive, you will need an "Oauth2" credential to make the GUI switch to work.

1. Go to [Google APIs Console](https://console.cloud.google.com/) and make your own project.

2. Search for '**Google Drive API**', select the entry, and click '**Enable**'.

3. Select '**Credentials**' from the left menu, click '**Create Credentials**', select '**OAuth client ID**'.

4. Now, the product name and consent screen need to be set, so click '**Configure consent screen**' and follow the instructions. Once finished:
    * Select '**Application type**' to be Web application. Enter an appropriate name.
    * Input `http://localhost:8080/` for '**Authorized redirect URIs**' and click '**Create**'.

5. Click '**Download JSON**' on the right side of Client ID to download the file.

6. Rename the file to `client_secrets.json` and place it in the path that the script exists.

7. Toggle the '**Back up to Cloud**' switch on the GUI, set **Google Drive** as storage provider on settings window and it will ask you to log in once you press the **Backup** button. If you're using the CLI version you need to set the JSON value to `true`.


# [Option 2] Setting Up Dropbox

To sync your backups to your Dropbox, you will need an access token to make the GUI switch to work.

1. Visit the [Dropbox Developer Console](https://dropbox.com/developers/apps) and make your own app.

2. Choose **'Scoped access'** and **'App folder'** access.

3. Give your app a descriptive name.

4. Navigate to the "Permissions" tab and enable the following permissions:
    * files.metadata.write
    * files.metadata.read
    * files.content.write
    * files.content.read
5. Click **'Generate'** to create an access token.

6. Grab token and paste it to the **'dropbox_access_token'** field (within settings.json)

7. Enable the **'Back up to Cloud'** option (GUI) or set the corresponding JSON value to **true** (CLI).

8. Select **Dropbox** as the storage provider.