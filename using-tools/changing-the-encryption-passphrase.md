---
description: >-
  This page describes how to change the encryption passphrase of an existing
  backup and keep all its versions
---

# Changing the encryption passphrase

Every file at the destination is encrypted with the passphrase of the backup. Changing the passphrase therefore means that all files have to be downloaded, encrypted again, and uploaded. If you only change the passphrase in the backup configuration, the next backup stops with the message "You have attempted to change a passphrase to an existing backup, which is not supported".

If you do not need the existing versions, it is easier to create a new backup with the new passphrase and another destination folder, and to delete the old backup later.

To keep the versions, use the [RecoveryTool](../duplicati-programs/command-line-interface-cli-1/recoverytool.md) as described on this page. The files with the new passphrase are placed in a new folder at the destination, so the old backup is not changed and can be used until you have checked the new one.

{% hint style="warning" %}
Someone who has the old passphrase and a copy of the old files can still read them. If the passphrase was exposed, change it as soon as possible, delete the old files, and treat the data that was in the backup as exposed.
{% endhint %}

## Before you start

* Make sure you have the old passphrase, and store the new one in a safe place. The backup cannot be read without it.
* You need free space on the computer for all the files at the destination, and room at the destination for a second copy of them.
* Make sure that the backup does not run until all steps are done, for example by turning off "Automatically run backups" on the "Schedule" step.

## 1. Encrypt the files again

Download the files and encrypt them with the new passphrase. The working folder must be empty:

```sh
duplicati-recovery-tool recompress zip "<destination url>" "<working folder>" \
  --reencrypt --passphrase="<old passphrase>" --new-passphrase="<new passphrase>"
```

The destination is only read. While a file is processed, it is decrypted in the working folder and in the temporary folder, so use a folder that others cannot read. The last lines must report 0 errors. If there are errors, find the cause and start again with an empty working folder.

If the backup uses the options `--prefix` or `--file-hash-algorithm`, add them with the same values.

{% hint style="info" %}
On Windows, the tools are `Duplicati.CommandLine.RecoveryTool.exe` and `Duplicati.CommandLine.SyncTool.exe`. Write the command on one line, without the `\`.
{% endhint %}

## 2. Upload to a new folder

Copy the contents of the working folder to a new, empty folder at the destination. The [SyncTool](../duplicati-programs/command-line-interface-cli-1/synctool.md) can do this for all destinations:

```sh
duplicati-sync-tool "file://<working folder>" "<new destination url>"
```

{% hint style="warning" %}
The SyncTool makes the target the same as the source, and deletes other files there. Check that the URL has the new folder, and not the folder of the old backup.
{% endhint %}

## 3. Change the backup configuration

Edit the backup. On the first step, enter the new passphrase, and on the "Destination" step, change the folder to the new one. Save the backup, but do not run it yet.

Then open "Database" from the menu of the backup and click "Recreate (delete and repair)". This builds the [local database](../detailed-descriptions/database-and-storage/the-local-database.md) from the files in the new folder.

On the command line, delete the local database, or choose a new file with `--dbpath`, and run the `repair` command with the new URL and passphrase:

```sh
duplicati-cli repair "<new destination url>" --dbpath="<new database path>" --passphrase="<new passphrase>"
```

## 4. Check the new backup

1. Run the backup. It should complete without uploading the existing data again.
2. Check that the earlier versions are listed on the "Restore" page.
3. Restore a few files from an older version to another folder and look at them.

When everything works, turn on the schedule again and delete the old folder at the destination and the working folder. Also export the configuration again if you keep a copy of it, as the old copy has the old passphrase and folder. Copies of the backup at other destinations are not changed by these steps.
