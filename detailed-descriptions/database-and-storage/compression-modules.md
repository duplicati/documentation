---
description: This page describes the compression modules that pack the backup volumes
---

# Compression modules

Duplicati packs the data of a backup into volumes: `dblock` files with the data, `dindex` files with the index and `dlist` files with the file lists. The compression module decides the format of these files. It is chosen with `--compression-module`:

| Module  | Format     | File extension | Reads with            |
| ------- | ---------- | -------------- | --------------------- |
| `zip`   | ZIP        | `.zip`         | any ZIP application   |
| `tgz`   | tar + gzip | `.tgz`         | `tar`                 |
| `tzstd` | tar + Zstd | `.tzstd`       | `tar` with `zstd`     |

`zip` is the default. `tgz` and `tzstd` are available from canary 2.3.0.101 (2026-05-04) and beta 2.3.1.0 / stable 2.4.0.0.

There is no xz module. For volumes that the tools of a Linux system read as they are, use `tgz`.

## Options

| Module  | Option                     | Values                                                          | Default   |
| ------- | -------------------------- | --------------------------------------------------------------- | --------- |
| `zip`   | `--zip-compression-level`  | `0` (none) to `9` (smallest)                                    | `9`       |
| `zip`   | `--zip-compression-method` | `None`, `Deflate`, `BZip2`, `LZMA`, `PPMd`, `ZStandard`         | `Deflate` |
| `tgz`   | `--tgz-compression-level`  | `0` (none), `1` (fastest), `2` (normal), `3` (smallest)         | `2`       |
| `tgz`   | `--tgz-memory-buffer`      | `true` to keep the data in memory instead of in temporary files | `false`   |
| `tzstd` | `--tzstd-compression-level` | `1` (fastest) to `22` (smallest)                               | `10`      |
| `tzstd` | `--tzstd-memory-buffer`    | `true` to keep the data in memory instead of in temporary files | `false`   |

`--zip-compression-level` only applies to the `Deflate` method.

## Changing the module of a backup

The module can be changed on a backup that already exists. The volumes that are there keep their format, new volumes get the new one, and both are read on a restore.

## Reading a volume without Duplicati

A `tgz` volume opens with `tar`:

```
tar -tzvf duplicati-b7f65776a530b41139f41ee2c804cbbb6.dblock.tgz
```

A `tzstd` volume needs `zstd` installed:

```
tar --zstd -tvf duplicati-b77c424549d0e4c72a574b7540722d470.dblock.tzstd
```

Each volume holds a `manifest` and its entries. In a `dblock` file the entries are the data blocks, named by their hash, so a file of the source is not found there by its name. The tar formats end with an extra entry named `.eof-header`, which Duplicati uses for fast access to the entries.

A volume of an encrypted backup has the extension of the encryption after it, such as `.tgz.aes`, and has to be decrypted before it can be opened. To get files back from the volumes without the local database, use the [recovery tool](../../duplicati-programs/command-line-interface-cli-1/recoverytool.md).
