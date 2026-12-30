---
description: >-
  This page describes how to move an existing Duplicati setup from running as
  a user to running as a Windows Service, or back
---

# Migrating between user and Windows Service

When Duplicati runs from the [TrayIcon](../../duplicati-programs/trayicon.md) it runs as the logged in user, and when it runs as a [Windows Service](run-duplicati-as-a-windows-service.md) it runs as the LocalSystem account. The two are separate instances, each with its own data folder, so a newly installed service starts with no backups configured, even if the user already has backups set up.

This page explains how to move the backup configurations, settings and local databases from one to the other. The steps are the same in both directions:

1. Decrypt the server database in the context you are moving from
2. Stop Duplicati and move the data folder
3. Lock down the permissions on the new data folder
4. Start Duplicati in the new context and check the setup

{% hint style="info" %}
The commands on this page assume the default install folder `C:\Program Files\Duplicati 2`. Commands that are marked as elevated must be run from a command prompt started with "Run as administrator".
{% endhint %}

## The two data folders

All the configuration is stored in the data folder, which holds the [server database](../../detailed-descriptions/database-and-storage/the-server-database.md) `Duplicati-server.sqlite` and a [local database](../../detailed-descriptions/database-and-storage/the-local-database.md) for each backup. The default locations are:

| Context                   | Data folder                                                                       |
| ------------------------- | --------------------------------------------------------------------------------- |
| User (TrayIcon or Server) | `%LOCALAPPDATA%\Duplicati`, usually `C:\Users\<username>\AppData\Local\Duplicati` |
| Windows Service           | `C:\ProgramData\Duplicati`                                                        |

If the service was first installed with a version older than 2.1.0.108, the service data folder can instead be `C:\Windows\System32\config\systemprofile\AppData\Local\Duplicati`. If you have set `--server-datafolder` or `DUPLICATI_HOME`, use that folder instead. See the [database location](../../detailed-descriptions/database-and-storage/the-server-database.md#database-location) section for details.

From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1, a server on Windows that has no backups warns when it finds a server database in another data folder: the folder of the service, or `AppData\Local\Duplicati` or `AppData\Roaming\Duplicati` in a user profile it can read. The warning names the folder and links to this guide. It is removed once the server has a backup. Nothing is moved automatically.

## Why the database must be decrypted

From Duplicati 2.3, the secrets in the server database are [encrypted with a key](../../detailed-descriptions/database-and-storage/the-server-database.md#securing-the-database) that is stored in the Windows Credential Manager of the account that runs Duplicati. The user and the LocalSystem account do not share credentials, so a database that is copied as-is cannot be read in the other context, and Duplicati will refuse to start with it.

Starting Duplicati once with `--disable-db-encryption=true` removes the encryption, and the database can then be moved. When Duplicati starts in the new context, it encrypts the database again with a key that belongs to that account.

{% hint style="warning" %}
While the database is decrypted, the backup passphrases and destination credentials are stored in readable form. Do the migration in one go, and do not leave copies of the decrypted database behind.
{% endhint %}

If you have supplied your own key with `--settings-encryption-key`, `SETTINGS_ENCRYPTION_KEY` or `preload.json`, you can skip the decryption step and instead supply the same key in the new context.

## From user to Windows Service

### 1. Set a login password (optional)

Since Duplicati will now run as a service and the TrayIcon will run in your user account, the two cannot securely communicate without a password. Without the TrayIcon you cannot get access to Duplicati either, so you can start by visiting "Settings" and click "Change Password". Make sure you store the password securely.

### 2. Decrypt the database

If the service is already installed, for example because you selected it when you upgraded, stop it first from an elevated command prompt. It uses port 8200, and the Server in this step would otherwise stop with the error "address already in use":

```
sc stop Duplicati
```

Right-click the TrayIcon and choose "Quit", so Duplicati is no longer running. Then start the Server from a regular (not elevated) command prompt, as the same user:

{% code overflow="wrap" %}

```
"C:\Program Files\Duplicati 2\Duplicati.Server.exe" --disable-db-encryption=true
```

{% endcode %}

Wait until the server has started, then press Ctrl+C to stop it again. The database is now decrypted.

### 3. Install the service

If the service is not installed yet, install it as described in [Run Duplicati as a Windows Service](run-duplicati-as-a-windows-service.md). The service starts automatically and creates a new, empty data folder in `C:\ProgramData\Duplicati`. If you stopped the service in step 2, leave it stopped and go on to the next step.

### 4. Stop the service and move the data folder

Stop the service from an elevated command prompt, unless you stopped it in step 2:

```
sc stop Duplicati
```

Rename the empty folder that the service created, and copy the user data folder to the service location:

{% code overflow="wrap" %}

```
ren "C:\ProgramData\Duplicati" Duplicati.empty
robocopy "C:\Users\<username>\AppData\Local\Duplicati" "C:\ProgramData\Duplicati" /E
```

{% endcode %}

After the copy has completed, rename the old user folder, for example to `Duplicati.migrated`. This keeps a fallback, and makes sure that neither the TrayIcon nor a backup can keep using the old folder unnoticed. Remember that the database in this folder is now unencrypted.

### 5. Lock down the folder permissions

The server [refuses to use a data folder](../../detailed-descriptions/database-and-storage/the-server-database.md#limited-access-to-the-database-folder) that other accounts can access, and the copied folder does not have the permissions the service expects. Apply them from the elevated command prompt:

{% code overflow="wrap" %}

```
"C:\Program Files\Duplicati 2\Duplicati.CommandLine.ConfigureTool.exe" secure-datafolder --for-service --datafolder="C:\ProgramData\Duplicati"
```

{% endcode %}

### 6. Start the service

```
sc start Duplicati
```

The service now runs with the migrated configuration and encrypts the database with its own key.

### 7. Reconnect the TrayIcon (optional)

The [access password](../../detailed-descriptions/configuration-and-management/duplicati-access-password.md) is stored in the server database, so the service now uses the password from the user setup, and not the password that the installer generated. If you changed the password in step 1, you know the password and do not need to assign it now. If you did not change the password, you can set a new password from the elevated command prompt:

{% code overflow="wrap" %}

```
"C:\Program Files\Duplicati 2\Duplicati.WindowsService.exe" reset-password
```

{% endcode %}

Then start Duplicati from the shortcut, right-click the TrayIcon, choose "Change Password" and enter the new password.

When the installer has set up the service, the Duplicati shortcuts start the TrayIcon with `--no-hosted-server`, so it connects to the service. If you have installed the service manually, change the shortcuts as described in [Running the Server as a Windows Service](./#running-the-server-as-a-windows-service). Without this option the TrayIcon starts its own, empty, instance as the user.

{% hint style="warning" %}
If you start Duplicati now, without `--no-hosted-server` it will run a different instance, usually on port `8300` and the Windows Service instance will use port `8200`. This can be quite confusing, so removing or renaming the old folder is recommended so a stray Duplicati will at least be empty and not look like it is the Windows Service instance.
{% endhint %}

Finally, go through the [checks after the migration](migrating-between-user-and-windows-service.md#checks-after-the-migration).

## From Windows Service to user

### 1. Decrypt the database

The key for the service database belongs to the LocalSystem account, so the service itself must do the decryption. The simplest way to pass the option to the service is with a [preload.json](../../detailed-descriptions/configuration-and-management/preload-settings.md) file. From an elevated editor, create the file `C:\Program Files\Duplicati 2\preload.json` with this content:

```json
{
  "args": {
    "server": ["--disable-db-encryption=true"]
  }
}
```

If the file already exists, add the argument to the existing `server` list instead. Then restart the service from an elevated command prompt, so it starts once with the option, and stop it again:

```
sc stop Duplicati
sc start Duplicati
sc stop Duplicati
```

Give the service a little time to start before stopping it. Then remove the argument from `preload.json` again (or delete the file if you created it).

### 2. Remove or disable the service

The service must not start again and re-encrypt the database before it is copied, and the service and the user instance should not both run the same backups. If the service was installed with the installer, run the installer again and deselect "Install Duplicati as a Windows Service". This also changes the shortcuts so the TrayIcon hosts the server itself. If the service was [installed manually](../../duplicati-programs/service.md#uninstall-service), run:

{% code overflow="wrap" %}

```
"C:\Program Files\Duplicati 2\Duplicati.WindowsService.exe" UNINSTALL
```

{% endcode %}

### 3. Move the data folder

Make sure the TrayIcon is not running. If the user already has a data folder, rename it first, and then copy the service data folder from the elevated command prompt:

{% code overflow="wrap" %}

```
ren "C:\Users\<username>\AppData\Local\Duplicati" Duplicati.old
robocopy "C:\ProgramData\Duplicati" "C:\Users\<username>\AppData\Local\Duplicati" /E
```

{% endcode %}

After the copy has completed, rename the old service folder, for example to `C:\ProgramData\Duplicati.migrated`.

### 4. Lock down the folder permissions

Run the ConfigureTool as the user that will run Duplicati, this time without `--for-service`, so the user is given access to the folder:

{% code overflow="wrap" %}

```
"C:\Program Files\Duplicati 2\Duplicati.CommandLine.ConfigureTool.exe" secure-datafolder --datafolder="%LOCALAPPDATA%\Duplicati"
```

{% endcode %}

If this fails with an access error, run it from an elevated command prompt that is started by the same user.

### 5. Start Duplicati

Start Duplicati from the shortcut. The TrayIcon now hosts the server, uses the migrated configuration, and encrypts the database with a key that belongs to the user. The TrayIcon signs you in automatically, so the access password does not need to be changed.

If you edited the shortcuts by hand to connect to the service, remove `--no-hosted-server`, `--hosturl` and `--webservice-password` from them again.

## Checks after the migration

### Local database paths

The server database stores the path of the local database for each backup. Backups created with Duplicati 2.3.1.0 or later store the path relative to the data folder, and follow the folder when it is moved. Backups created with earlier versions store the full path, which still points to the old folder after the migration.

For each backup, open "Database" from the backup's menu and look at the path under "Placement". If it points to the old data folder, change it to the same file name in the new data folder and click "Save". Do not use "Move existing database", as the file has already been moved.

If the path is wrong, Duplicati creates a new, empty database there, and the backup fails with a message that starts with "Found ... remote files that are not recorded in local storage". From canary 2.4.2.101 (2026-12-18) and beta 2.4.2.2, the message says that the local database is empty. Correct the path as described above, and run the backup again. If the old folder was not renamed, the backup instead continues to use the database in the old folder, which is why renaming it is recommended.

{% hint style="warning" %}
Do not use "Repair" or change the destination to a new folder to get past this message. Repair does not correct the path, and can delete remote files that the database does not know. With a new folder, the backup starts over without the existing versions.
{% endhint %}

### Things that change with the account

The backups are the same after the migration, but they now run as a different account:

- **Source paths**: Entries such as `%MY_DOCUMENTS%`, `%DESKTOP%` and `%HOME%` are resolved for the account running Duplicati. As a service, they no longer point to the user's folders. Replace them with full paths, such as `C:\Users\<username>\Documents`. From canary 2.4.2.101 (2026-12-18) and beta 2.4.2.2, the service also offers the home folder of each user as a source, such as "Home (alice)", which is stored as `%USER_HOME_alice%` and points to the same folder for the user and the service. See [Backing up the files of the users](run-duplicati-as-a-windows-service.md#backing-up-the-files-of-the-users).
- **Network drives**: Mapped drive letters belong to the user session and do not exist for the service. Use UNC paths (`\\server\share`), and make sure the account has access to the share, or use a remote `SMB` source or destination.
- **Locked files**: The service has the privileges needed to read locked files and [uses VSS by default](./#handling-locked-files). A regular user does not, so after moving to the user context, locked files and files belonging to other users are skipped with warnings.
- **Credential Manager**: Secrets stored in the Windows Credential Manager, such as those used by a [secret provider](../../detailed-descriptions/security-and-secrets/using-the-secret-provider/local-providers.md), are per account and must be created again for the new account.
- **HTTPS**: The certificates are stored in the server database and follow it. If the new context should use HTTPS and the migrated database has no certificates, [configure HTTPS](../../detailed-descriptions/configuration-and-management/configuring-https.md) again.
- **Port**: The service listens on port 8200. A TrayIcon instance that hosts its own server while the service is running picks another port, usually 8300, so check which instance a bookmark points to.

When you have verified that the backups run as expected, delete the renamed folders (`Duplicati.migrated`, `Duplicati.empty` or `Duplicati.old`). The folder from the old context contains a decrypted copy of the server database.
