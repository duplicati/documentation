---
description: This page describes the Google Drive storage destination
---

# Google Drive Destination

Duplicati supports using [Google Drive](https://workspace.google.com/products/drive/) as a storage destination. Note that Duplicati stores compressed and encrypted volumes in Google Drive and does not store files so they are individually accessible from Google Drive.

## User interface

<figure><picture><source srcset="../../.gitbook/assets/Screenshot 2025-11-03 at 15.15.23.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/Screenshot 2025-11-03 at 15.15.30.png" alt="View of configuration of the Google Drive destination"></picture><figcaption></figcaption></figure>

To configure the Google Drive destination you need to pick a unique folder name for the backups, and then authorize Duplicati to work on your behalf. Simply click the "AuthID" link in the text field and the authentication process will start and fill out the "AuthID" when you are done.

## URL format from Commandline

To use Google Drive, use the following URL format:

```
googledrive://<folder>/<subfolder>?authid=<authid>
```

To use Google Drive you must first obtain an `AuthID` by using a Duplicati service to log in to Google and approve the access. See the [page on the OAuth Server](../../duplicati-programs/oauth-server.md) for different ways to obtain an AuthID.

From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.2, Duplicati uses version 3 of the Drive API, where it used version 2 before. The options and the login are the same, so existing backups need no changes.

## Access levels

Duplicati can work with limited access to Google Drive, where it only has access to its own files. This access is recommended, because it prevents accidents where files not relevant for Duplicati can be read or written. On the community server, this option is called "Google Drive (limited)".

Unfortunately, the security model in Google Drive sometimes resets the access, cutting off Duplicati from accessing the files it has created. If this happens, it is not currently possible to re-assign access to Duplicati.

To recover from this situation, you must download the files from Google Drive, then delete them in Google Drive, and finally re-upload the files using the [Duplicati BackendTool](../../duplicati-programs/command-line-interface-cli-1/backendtool.md).

You can also choose to [run your own OAuth server](../../detailed-descriptions/configuration-and-management/running-a-self-hosted-oauth-server.md), and you can configure this to grant Duplicati full access to all files in Google Drive.

## Team folder

If you need to use a Team Drive, set the option `--googledrive-teamdrive-id` to the ID for the Team Drive to use. If this is not set, it will use the personal Google Drive. For example:

```
googledrive://folder/subfolder?authid=<authid>&googledrive-teamdrive-id=<team id>
```

On a shared drive, permanently deleting a file requires the "Manager" role. If Duplicati has the "Content manager" role, deletes fail. From canary 2.4.1.103, set `--googledrive-use-trash` to move deleted files to the trash instead, which the "Content manager" role is allowed to do:

```
googledrive://folder/subfolder?authid=<authid>&googledrive-teamdrive-id=<team id>&googledrive-use-trash=true
```

Files in the trash still use storage until the trash is emptied, which Google Drive does automatically after 30 days. The option also works for a personal Google Drive.
