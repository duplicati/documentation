---
description: This page describes how to back up the messages of an IMAP mailbox with Duplicati
---

# IMAP mailbox backup

Duplicati can back up the messages of a mailbox directly from the mail server with IMAP. The mailbox is added to a backup as a [remote source](../configuration-and-management/remote-sources.md). The messages are restored as `.eml` files, which most mail programs can open.

{% hint style="info" %}
IMAP mailbox backup is available from canary 2.4.2.102 (2026-12-26) and beta 2.4.2.2.
{% endhint %}

For Microsoft 365 and Google Workspace, there are also separate sources that cover more than mail. See [Microsoft 365 backup and restore](office-365-backup-and-restore.md) and [Google Workspace backup and restore](google-workspace-backup-and-restore.md).

## How it works

Each mail folder becomes a folder in the backup, and each message becomes a file. The file is named after the unique id that the server gave the message, and holds the message exactly as the server stores it, including the attachments:

```
/mail/work/INBOX/1.eml
/mail/work/INBOX/2.eml
/mail/work/Archive/2025/1.eml
```

* The mailbox is opened read-only. The messages are not marked as read, and nothing on the server is changed.
* All folders and messages are listed when the backup starts, so a large mailbox can take a while before the first message is read. After the first backup, only new messages are downloaded.
* A message that is moved to another folder gets a new id, and shows up as a new file there. Its content is already in the backup, so it is not uploaded again.
* A message that is deleted on the server is still in the older versions of the backup, until they are removed by the [retention settings](../configuration-and-management/retention-settings.md).
* Whether a message is read, flagged or answered is not part of the backup. Contacts and calendars are not part of an IMAP mailbox, and are not included.

A character that a file name cannot have on Windows is written as `%XX` in the folder name, and so are a space at the start and a space or period at the end. The folder `Offers: 2026` is stored as `Offers%3A 2026`. The paths are the same on every operating system.

## Sign in to the mailbox

The source signs in with a username and a password. Mail providers often do not accept the normal password of the account:

* **Gmail** needs an [app password](https://support.google.com/accounts/answer/185833), which requires 2-Step Verification on the account. Google Workspace accounts may not allow this, so use the [Google Workspace source](google-workspace-backup-and-restore.md) for them.
* **Outlook.com and Microsoft 365** do not accept a password for IMAP, so they cannot be used with this source. Use the [Microsoft 365 source](office-365-backup-and-restore.md) for a Microsoft 365 mailbox.
* Other providers may need IMAP access to be turned on, or an app password to be created, in the settings of the account.

## Back up a mailbox

### In the user interface

On the "Source Data" step of the backup, click "Add remote path" and pick "IMAP mailbox". Fill in these fields:

* **Server**: the name of the mail server, such as `imap.example.com`.
* **Port**: leave it empty to use port 993 with SSL, and port 143 without it.
* **Mail folder**: leave it empty for the whole mailbox, or enter a folder to back up only that folder and the folders below it, see [Choose the folders](#choose-the-folders).
* **Use SSL**: on by default. Keep it on if the server supports it, which nearly all do.
* **Username** and **Password**: see [Sign in to the mailbox](#sign-in-to-the-mailbox).

Test the connection, and then click "Use remote source". The mailbox is shown in the source tree like a folder.

### On the command line

On the command line, the mailbox is given as a remote source path in the format `@<mount point>|<url>`:

```sh
duplicati-cli backup <destination url> \
  "@/mail/work|imap://mail.example.com/?use-ssl=true&auth-username=jane%40example.com&auth-password=..."
```

The messages are then stored below `/mail/work/`. On Windows, `/mail/work` is placed on the current drive, such as `C:\mail\work\`.

Special characters in the username and password must be URL encoded, such as `%40` for `@` and `%20` for a space.

{% hint style="warning" %}
Always set `use-ssl=true` if the server supports it, which nearly all do. Without it, the connection is only encrypted if the server offers it, so the password can be sent unprotected.
{% endhint %}

Use the [SourceTool](../../duplicati-programs/command-line-interface-cli-1/sourcetool.md) to check the URL and see the folders before you run the backup:

```sh
duplicati-source-tool list "imap://mail.example.com/?use-ssl=true&auth-username=jane%40example.com&auth-password=..."
```

### Choose the folders

To back up a single folder and the folders below it, enter it as the mail folder in the user interface, or add it as the path of the URL. Separate the levels with `/`, and use the same upper and lower case letters as the server:

```
imap://mail.example.com/Archive/2025?use-ssl=true&auth-username=...
```

To leave out folders, add [filters](../security-and-secrets/filters-in-duplicati.md). This leaves out the folder `Trash`:

```sh
--exclude="*/Trash/"
```

On Windows, the filter is `*\Trash\`. The names of the folders for deleted and unwanted messages differ between servers, so look them up with the SourceTool.

{% hint style="info" %}
Gmail shows a message in one folder for each of its labels, and again in the folder `All Mail`. The message is stored only once in the backup, but it is downloaded for each folder. You can leave out the folders you do not need.
{% endhint %}

## Configuration options

| Option                       | Description                                                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `auth-username`              | The username for the mail server, which is often the mail address. Required                                                      |
| `auth-password`              | The password, or the app password. Required                                                                                      |
| `use-ssl`                    | Encrypt the connection from the start. Uses port 993. Without it, port 143 is used, with STARTTLS if the server offers it       |
| `accept-specified-ssl-hash`  | Accept a server certificate with this hash, such as a self-signed one                                                            |
| `accept-any-ssl-certificate` | Accept any server certificate. This is not secure, so only use it for testing                                                    |
| `ignore-revocation-failure`  | Accept the server certificate when it cannot be checked whether it was revoked                                                   |

If the server uses another port, add it after the host name, as in `imap://mail.example.com:1993/`.

## When a backup fails

* If Duplicati cannot connect or sign in, or the folder in the URL does not exist, the mailbox is not backed up. The backup fails if it has no other sources. If it does, it completes with a warning, see [Remote sources](../configuration-and-management/remote-sources.md).
* If a folder is deleted and created again on the server while the backup runs, its messages are not read, and the backup warns about this. Run the backup again.

## Restore

The messages are [restored](../../getting-started/restoring-files.md) as `.eml` files to a local folder. Set a restore path, as the original location is the mount point of the source:

```sh
duplicati-cli restore <destination url> "*/INBOX/*" --restore-path=/home/user/restored-mail
```

Duplicati does not restore into a mailbox. To put messages back on the server, open or import the `.eml` files with a mail program that is connected to the mailbox, and move them to a folder there.
