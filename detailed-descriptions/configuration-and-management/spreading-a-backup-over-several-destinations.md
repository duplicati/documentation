---
description: >-
  This page describes how to spread the files of a backup over several
  destinations with the RAID 0 destination
---

# Spreading a backup over several destinations (RAID 0)

From canary 2.4.2.101 (2026-12-18), the RAID 0 destination makes two or more destinations look like one. Each remote file of the backup is stored on one of them, so their space adds up. This is useful when no single destination is large enough for the backup, for example two cloud accounts with a free allowance each, or two drives.

{% hint style="danger" %}
RAID 0 has no redundancy. Each remote file is on exactly one destination, so the backup cannot be restored if any of the destinations is lost. To keep copies of a backup in more than one place, use [multiple backup destinations](multiple-backup-destinations.md) instead.
{% endhint %}

## Configuring from the commandline

The destination url is `raid0://`, and the destinations are given with the options `--raid0-destination-1`, `--raid0-destination-2` and so on:

```
duplicati-cli backup raid0:// /data \
  --raid0-destination-1="s3://bucket-a/backup?auth-username=...&auth-password=..." \
  --raid0-destination-2="file:///mnt/disk2/backup"
```

* At least two and at most 10 destinations can be given. They are numbered without gaps, so `--raid0-destination-3` needs `--raid0-destination-2`.
* Options for one destination go in its url, as with any [destination url](../../backup-destinations/destination-overview.md). The other options of the backup go to every destination.
* A destination cannot itself be a RAID 0 destination.
* The destination urls hold the credentials, so the server stores the `--raid0-destination-N` options encrypted, and leaves them out of an [export](import-and-export-backup-configurations.md) without passwords.

The user interface has no editor for the RAID 0 destination yet.

## Where the files go

A new remote file goes to the destination that its name selects: the SHA-256 hash of the name, modulo the number of destinations. The files spread evenly over the destinations, and Duplicati needs to store nothing about where each file is. A file that is already on a destination is replaced there.

To find the existing files, Duplicati lists all destinations, and reads or deletes each file where it is. A file that is not where its name places it, for example after another destination was added, is still found. If the same file is on more than one destination, it is used from the first one with a warning, and deleted from all of them.

If a destination cannot be listed, the operation fails, rather than treating the files on that destination as missing. If the folder on a destination is gone, the backup stops with "Missing file" errors.
