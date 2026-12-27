---
description: This page describes the backup size parameters that used in Duplicati
---

# Backup size parameters

Duplicati has a wide range of options that can be used to tweak the default behavior. As a rule, all parameters have a default value that fits most users, but it may increase performance to tweak some parameters. The two specific parameters for size have a visible and significant impact, and they are described here. A [more extensive explanation is provided on the forum](https://forum.duplicati.com/t/choosing-sizes-in-duplicati/17683).

## Block size

As mentioned in the section on [how backup works](how-backup-works.md), the files are split into a sequence of blocks. The block size parameter defines how large these blocks are. Using a small block size increases the chance that blocks are deduplicated and reduces the amount of data to upload if a file has changed.

On the other hand, a small block size increases the number of blocks to keep track of, which may reduce overall performance.

Typically, deduplication happens within identical files (file copies) or within large files, where parts are updated. This means the gain from a small block size is unlikely to increase deduplication, but it does decrease the amount of data to store after a change (since changes less than a block cannot be expressed).

A typical value for the block size is between 100KiB for backups less than 3 GiB, and up to 1MiB.&#x20;

Importantly, since the block size is fixed, it is not possible to change it after running the initial backup. This is because there is no way to compare blocks of different sizes, so it would essentially be a new backup if the size was changed.

### Virtual machine disks and disk images

A virtual machine disk or a disk image is one large file that is changed in place: data is overwritten where it is, and nothing is inserted in the middle. The blocks that have not changed are found again in the next backup and are not uploaded.

Each place that has changed costs a whole block, however small the change is. A running virtual machine writes to many places on its disk, so the upload can be much larger than the data that has changed. As an example, these uploads were measured with a 512 MiB file:

| Changes since the last backup            | Block size | Uploaded |
| ---------------------------------------- | ---------- | -------- |
| Only the timestamp                       | 1 MiB      | 3 KiB    |
| 20 writes of 4 KiB                       | 1 MiB      | 20 MiB   |
| 2,000 writes of 4 KiB (7.8 MiB in total) | 1 MiB      | 506 MiB  |
| 2,000 writes of 4 KiB (7.8 MiB in total) | 100 KiB    | 163 MiB  |

When the timestamp or the size of the file has changed, the whole file is read to find the changed blocks. The backup of a large disk file therefore takes time, even when little is uploaded.

If the uploads are too large, there are two ways to reduce them:

* Make a separate backup for the disk files with a smaller block size, such as `--blocksize=100KB`. This increases the number of blocks to keep track of, as described above, and the block size must be set before the first backup.
* Run Duplicati inside the virtual machine and back up the files there, instead of the disk file.

## Remote volume size

The remote volume size defines what size files are restored on the remote destination. When changing the remote volume size, it directly affects the number of files stored on the remote destination. Ignoring deduplication and compression, you can roughly estimate the number of files by dividing the source size with the remote volume size.

Having a large volume size decreases the overhead associated with each file, such as headers, initial transfer handshake, smaller lists, etc. However, as described in the section on [how restore works](../understanding-restore/how-restore-works.md), it is required that a full remote volume is downloaded to restore even a small file. If your use case requires restoring multiple small files, they may be scattered across multiple remote volumes, causing a large download and processing overhead.

The optimal size depends both on the source size, the need to restore small files, and the network speed. If you are using a cloud-based provider, the speed is usually limited by your connection speed, and here a reasonable volume size is around 50-500 MiB. If you are on a local network, it may be acceptable to use a remote volume size in the range of 500-2000MiB.
