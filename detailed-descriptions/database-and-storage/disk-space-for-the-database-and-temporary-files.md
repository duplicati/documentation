---
description: This page describes what Duplicati writes to the local disk during a backup or a restore, how much space it needs, and how to move it to another disk
---

# Disk space for the database and temporary files

Besides the files it backs up and restores, Duplicati writes to two places on the local disk: the [local database](the-local-database.md) of each backup, and a temporary folder. By default, both are on the system disk. On a machine with a small system disk, or a laptop with an SSD that cannot be replaced, it can be better to move them to another disk. This page describes what is written, how much space it needs, and how to move it.

## What is written where

| What | Default location | Option to move it |
| --- | --- | --- |
| The local database of a backup | The data folder, next to the [server database](the-server-database.md) | `--dbpath`, or **Placement** on the database page of the backup |
| Volumes waiting to be uploaded during a backup | The temporary folder | `--asynchronous-upload-folder`, or `--tempdir` |
| Volumes downloaded during a restore | The temporary folder | `--tempdir` |
| Temporary files of the SQLite database engine | The temporary folder | `--tempdir` |

The temporary folder is the one the operating system provides, such as `%TEMP%` on Windows and `/tmp` on Linux. The `--tempdir` option moves all of the temporary files above to another folder. The folder must exist.

## During a backup

A backup packs the data into volumes, 50 MB each by default (`--dblock-size`). Each volume is written to the temporary folder and stays there until it is uploaded. With encryption, the encrypted copy of the volume is also written there, so the temporary folder receives about twice the size of the uploaded data.

At most, the temporary folder holds one volume for each compressor and one for each upload:

```
(--concurrency-compressors + --asynchronous-upload-limit) × --dblock-size
```

With the defaults, this is (4 + 4) × 50 MB = 400 MB. When the destination is a local folder, `--asynchronous-upload-limit` is 1 unless it is set (from canary 2.4.1.102 and stable 2.4.1.1), so less is needed.

From canary 2.4.1.104 (2026-11-28) and beta 2.4.2.0, if the temporary folder does not have this much free space, the backup lowers the number of compressors and uploads that were not set, and logs a message. Before that, a backup could fail part way through when the temporary folder ran out of space.

## During a restore

A restore downloads the volumes that hold the data it needs to the temporary folder. With encryption, the decrypted copy is written there as well, so the temporary folder receives about twice the size of the downloaded volumes.

A downloaded volume is kept while some of its data is still needed, so that it is not downloaded again. How long that is depends on how the data is spread over the volumes:

* When large files are restored, each volume is used up quickly, and only a few volumes are kept at a time.
* When many small files, or files that changed over many versions, are restored, a volume can be needed until near the end of the restore. In the worst case, the temporary folder holds most of the downloaded volumes at once.

By default, there is no fixed limit. Volumes are removed only when the free space in the temporary folder falls below 1 GB (`--restore-volume-cache-min-free`). A large restore can therefore fill the temporary folder until only 1 GB is free. To set a limit, use `--restore-volume-cache-hint`, for example `--restore-volume-cache-hint=2gb`. The limit is a hint, and the volumes in use can go over it. A volume that was removed and is needed again is downloaded again, so a low limit means more downloads and more writes.

The `--restore-cache-max` option is a different cache. It keeps data blocks in memory and does not use the disk.

If the restore runs without the local database, such as with `--no-local-db` or when restoring on another machine, a temporary database is also built in the temporary folder.

## The local database

The size of the local database depends mostly on the number of files and on the number of blocks. With the default block size of 1 MB (`--blocksize`), a large file takes one block for each megabyte. Many small files make a larger database than a few large files of the same total size, as the example below shows.

The database is read and written throughout a backup and a restore, so a fast disk makes both faster.

To move the database of a backup, open the database page of the backup and use **Placement**. **Move existing database** moves the current file to the new location. On the command line, use `--dbpath`.

## Example

These numbers were measured with canary 2.4.2.101 on Windows, with the default options, encryption, `--asynchronous-upload-limit=4` and a local folder as the destination. They show the scale and depend on the data.

| | 50,000 files of 20 KB (1 GB) | 6 files of 512 MB (3 GB) |
| --- | --- | --- |
| Most used in the temporary folder during the backup | 401 MB | 380 MB |
| Written to the temporary folder during the backup | 2.1 GB | 6.1 GB |
| Size of the local database after the backup | 44 MB | 1 MB |
| Most used in the temporary folder during the restore | 1.0 GB | 490 MB |
| Most used in the temporary folder during the restore, with `--restore-volume-cache-hint=200mb` | 339 MB | |
| Written to the temporary folder during the restore | 1.9 GB | 6.0 GB |

The backup of the small files was 1 GB in total, so the restore held almost all of it in the temporary folder at once. With `--restore-volume-cache-hint=200mb`, it held a third of that, but volumes were downloaded again, and 4.0 GB instead of 1.9 GB was written to the temporary folder. Without encryption, the backup of the large files wrote 3.1 GB to the temporary folder.

## Choosing the disks

* Give the temporary folder at least the space a backup needs, as described above, and for restores, room for a large part of the backup. If the system disk is small, use `--tempdir` to put the temporary folder on a larger disk.
* To limit how much is written to the system disk, for example on a laptop with an SSD that cannot be replaced, move the temporary folder with `--tempdir`. `--restore-volume-cache-hint` limits the space a restore uses, but not the writes, which it can increase.
* Keep the local database on a fast local disk. A slow disk, such as a USB 2.0 drive or a disk with shingled recording (SMR), makes backups and restores slower.
* To set an option for every backup, add it under **Advanced options** in the settings. To set it for one backup, add it to the advanced options of that backup.
