To develop outside of the raspberry pi, I choose to use Visual Studio Code (my favorite editor), along with the sftp plugin.
This enables you automatically sync data between your computer and the raspberry pi, so no need to do any git push/pull, manual sftp transfers.

1. Install the sftp extension.

2. F1 -> stfp config

Update the file to look like this

    {
        "protocol": "sftp",
        "host": "<rpi-IP>",
        "username": "homeassistant",
        "password": "<yourpassword>",
        "remotePath": "/home/homeassistant/.homeassistant",
        "uploadOnSave": true
    }

Now do `F1 -> sftp download` and let the files sync. The next time you modify anything and save, the file will be automatically uploaded.