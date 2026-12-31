---
description: >-
  Give a backup the list of paths that changed since the previous backup, so it
  only examines those instead of scanning everything
---

# Change lists

By default, every backup run walks through all files and folders in the source and checks each one for changes. When another tool already knows what changed since the previous backup, such as a snapshot comparison of the file system or a sync tool, it can hand that list to the backup. The backup then examines only the listed paths and copies everything else from the previous backup.

{% hint style="info" %}
Change lists are available from canary 2.4.1.102 (2026-11-14) and beta 2.4.2.0.
{% endhint %}

For local folders, Duplicati can record the changes itself with the [file system watcher](file-system-watcher.md). A change list is for the cases the watcher does not cover: backups run from the command line, and changes made while the Duplicati server was not running.

## The list file

The option `--changed-files-list` takes the path to a text file with one entry per line:

```
E/data/photos/2026/img_0412.jpg
E/data/photos/2026/old.jpg
R/data/projects/new-folder
```

Each line is a marker directly followed by a full path, with no space between them:

| Marker | Meaning                                              |
| ------ | ---------------------------------------------------- |
| `E`    | Examine this entry only                              |
| `R`    | Rescan this path and everything below it             |

* A file that was changed or added is listed with `E`.
* A file that was deleted is listed with `E` as well. A listed path that no longer exists is removed from the backup.
* A folder that was added or deleted is listed with `R`, so that its contents are picked up or removed.
* A folder that was renamed is listed with `R` under both its old and its new path.
* A path outside the sources of the backup is ignored.

The file is UTF-8 text. On Windows the paths are written as `EC:\data\file.txt`.

{% hint style="warning" %}
The backup trusts the list. A change that is not in the list is not backed up, and the backup does not report it. Only use a list that is known to hold every change since the previous backup of this job, and run a backup without the list when in doubt. That backup scans everything and picks up whatever a list missed.
{% endhint %}

## Making the list in a script

The list is usually made right before the backup. A script set with `--run-script-before` can write the file and then turn the option on for this run, by printing it:

```bash
#!/bin/bash
LIST=/var/tmp/duplicati-changes.txt

# Write the changes since the previous backup to $LIST, one "E<path>" or "R<path>" per line
# ...

echo "--changed-files-list=$LIST"
```

If the script cannot tell what changed, it prints nothing, and the backup scans everything as usual. See [Scripts](../automation-and-integration/scripts.md) for how scripts are run.

File systems with snapshots can report the changes between two snapshots, for instance `zfs diff` on ZFS. A script can keep the snapshot of the previous backup, take a new one, and turn the reported changes into a list.

## When a change list cannot be used

A backup with `--changed-files-list` fails when it is combined with:

* `--changed-files`
* The USN journal on Windows (`--usn-policy` other than `off`)
* Following symbolic links (`--symlink-policy=follow`)
* Excluding empty folders (`--exclude-empty-folders`)
* Backing up alternate data streams
* A hardlink policy other than `all`

It also fails when the list file does not exist, or when a line does not start with `E` or `R`.
