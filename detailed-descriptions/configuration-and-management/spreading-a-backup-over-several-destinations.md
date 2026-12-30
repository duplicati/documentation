---
description: >-
  This page describes how to spread the files of a backup over several
  destinations with the RAID 0 and RAID 5 destinations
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

## Configuring in the user interface

From canary 2.4.2.102 (2026-12-26), the user interface has a form for the RAID 0 destination. Choose "RAID 0 (striping)" as the destination type, and enter the url of each destination. The form starts with two destinations, and "Add destination" adds one more, up to ten.

A destination that is saved is shown with its password hidden. It keeps its place in the list, so the destinations before it cannot be removed.

## Where the files go

A new remote file goes to the destination that its name selects: the SHA-256 hash of the name, modulo the number of destinations. The files spread evenly over the destinations, and Duplicati needs to store nothing about where each file is. A file that is already on a destination is replaced there.

To find the existing files, Duplicati lists all destinations, and reads or deletes each file where it is. A file that is not where its name places it, for example after another destination was added, is still found. If the same file is on more than one destination, it is used from the first one with a warning, and deleted from all of them.

If a destination cannot be listed, the operation fails, rather than treating the files on that destination as missing. If the folder on a destination is gone, the backup stops with "Missing file" errors.

## Keeping the backup when a destination is lost (RAID 5)

From canary 2.4.2.102 (2026-12-26), the RAID 5 destination spreads each remote file over three to ten destinations with parity, so the backup can still be restored when one of the destinations is lost. The space of one destination is used for the parity: with three destinations of 100 GB, the backup can use 200 GB.

The destination url is `raid5://`, and the destinations are given as for RAID 0, with the options `--raid5-destination-1`, `--raid5-destination-2` and so on:

```
duplicati-cli backup raid5:// /data \
  --raid5-destination-1="file:///mnt/disk1/backup" \
  --raid5-destination-2="s3://bucket/backup?auth-username=...&auth-password=..." \
  --raid5-destination-3="ssh://host/backup?auth-username=...&auth-password=..."
```

Each remote file is cut into one piece less than there are destinations, and one more part holds the parity of the pieces. Each destination gets one part. The name of a part starts with the name of the remote file and ends with `.raid5-` and the number of the part, the number of parts, the size of the file and an id of the upload. Each part ends with a hash of its contents, so a damaged part is noticed and the parity is used in its place.

When a destination is lost:

* **Reading works.** A restore, a recreate of the database and a test of the backup read the files from the other destinations, and log a warning. If two destinations are lost, the files cannot be read.
* **Writing and deleting need every destination.** A backup stops with an error, so no file is stored without the parity.
* **To get the parity back**, replace the lost destination with an empty one at the same number, and run an operation with `--raid5-rebuild`, such as `repair --raid5-rebuild`. The parts that are missing are then calculated from the other destinations and uploaded, which downloads every file that lacks a part. Nothing is uploaded in a dry run.

Some limits:

* The user interface has no form for the RAID 5 destination yet.
* The upload and download limits do not apply, and a warning in the log tells so.
* The connection test needs every destination.
