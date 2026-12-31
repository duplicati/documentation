---
description: This page describes the SQLite settings of the local database and how to change them
---

# SQLite settings of the local database

[The local database](the-local-database.md) is an SQLite database. Duplicati opens it with these SQLite settings (pragmas):

| Setting        | Value               |
| -------------- | ------------------- |
| `journal_mode` | `WAL`               |
| `synchronous`  | `NORMAL`            |
| `temp_store`   | `MEMORY`            |
| `cache_size`   | `-65536` (64 MiB)   |
| `mmap_size`    | `67108864` (64 MiB) |
| `threads`      | `8`                 |

## Changing the settings

The environment variable `CUSTOMSQLITEOPTIONS_DUPLICATI` changes these values or adds other settings. It holds `name=value` pairs, separated by `;`:

```
CUSTOMSQLITEOPTIONS_DUPLICATI=cache_size=-200000;journal_mode=DELETE
```

The variable is read by the program that runs the operation. For backups that are started from the user interface, set it for the server, the service or the Docker container.

A name that SQLite does not know is ignored without a message. When SQLite refuses a setting, a warning is logged and the operation continues with the other settings.

The values in the table are the ones Duplicati is tested with. Change them to try something out or to tune a very large database, and check that the operations you need still work.

## Exclusive locking

`locking_mode=EXCLUSIVE` does not work for all operations. A restore opens more than one connection to the database and fails with `database is locked`. In a test with the 2.4.2 code and 20,000 small files, a backup was also not faster with it than without.
