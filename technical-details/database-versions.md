---
description: >-
  This page describes what versions of the database is used in each version of
  Duplicati
---

# Database versions

Duplicati use a database named `Duplicati-server.sqlite` to keep track of all configured backups. This database contains sensitive information, such as connection credentials and encryption passphrases. To protect the information in the database, it is highly recommended that you set up an encryption key. Setting a key will ensure that all sensitive fields are encrypted and protected against a future leak of the database.

Besides the server database, Duplicati also has a [local database](../detailed-descriptions/database-and-storage/the-local-database.md) which is created for each configured backup. The local database is essentially a cache of what data is stored remotely, so the backup and restore operations can make queries without needing access to the remote destination. This database can be recreated from the remote data so it should generally not be backed up. It contains the paths from the local database, which may be sensitive information.

[Sync jobs](../detailed-descriptions/configuration-and-management/sync-jobs.md) use a separate sync database for each job instead of a local database. It keeps track of the files that were transferred, so later runs can find what has changed. Like the local database, it does not contain secrets, but it does contain the paths that are synchronized.

## Server database

<figure><picture><source srcset="../.gitbook/assets/server-database-3.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/server-database-4.png" alt=""></picture><figcaption><p>Schema overview of the server database</p></figcaption></figure>

The server database was updated in these versions:

Version 5 and less: 2.0.4.23 and earlier

Version 6: Duplicati 2.0.8.1

Version 8: Duplicati 2.1.0.0

Version 9: Duplicati 2.2.0.0

Version 11: Duplicati 2.3.0.0

Version 12: Duplicati 2.4.0.0

Version 13: Duplicati 2.4.1.101 (canary), adds the enabled flag for backups

## Local database

<figure><picture><source srcset="../.gitbook/assets/local-database.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/local-database-2.png" alt=""></picture><figcaption><p>Schema overview of the local database</p></figcaption></figure>

The local database was updated in these versions:

Version 10: 2.0.5.1

Version 11: 2.0.6.3

Version 12: 2.0.8.1

Version 14: 2.1.0.0

Version 17: 2.2.0.0

Version 19: 2.3.0.0

Version 22: 2.4.1.0

Version 23: 2.4.1.104 (canary, 2026-12-05) and 2.4.2.0 (beta), adds an index on the blocklist hashes

## Sync database

The sync database was added with sync jobs and was updated in these versions:

Version 0: 2.4.0.0

Version 1: 2.4.1.0
