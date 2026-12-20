---
description: This page describes how the restore process works from a high level
---

# How Restore Works

The core restore process is from a high level perspective:

* Figure out what files should be restored
* For each file
  * Locate each block required
  * For each block
    * Locate the block volume
    * Download block volume
    * Decrypt and decompress block
    * Append block to file
  * After file is restored, verify the content matches the original

This description is a bit simplified, as it would be incredibly slow to execute in the basic form shown here. For a more developer oriented description, see the forum post on [how the restore process works](https://forum.duplicati.com/t/how-the-restore-process-works/17684).

The part about "figuring out what files should be restored" can be described in more parts:

* Find the full list of files in the version to restore from
* Apply filters to only restore the requested files
* Skip files that exists and contains the correct content

If there is a local database, many of the steps can be reduced to a database query, and for this reason, Duplicati will build a temporary database during restore, if there is not already a local database.

## Sparse files

By default, a restored file is written in full, so a sparse file, such as a virtual machine disk or a disk image, takes its whole length on disk after a restore. From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, `--restore-sparse-files` leaves the blocks that only hold zeros as holes, so the file only takes the space of its data. A 4 GiB sparse file with 32 MiB of data takes 32 MiB on disk after such a restore.

* On Windows, the restored file is marked sparse. Other systems leave holes on file systems that support them.
* Only zeros past the current end of the file become holes. When an existing file is updated, the blocks inside it are always written, as it may hold older data there.
* The option has no effect with `--restore-preallocate-size`, which gives the file its full length first, or with `--restore-legacy`.

How the backup stores sparse files is described in [How Backup Works](../understanding-backup/how-backup-works.md#sparse-files).
