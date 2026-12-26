---
description: This page describes the destination that runs a command line tool
---

# Command Line Tool Destination

Some storage services have a command line tool, but no destination in Duplicati. The command line tool destination lets Duplicati use such a tool: for each operation, Duplicati runs a command that you give in an option.

{% hint style="info" %}
The command line tool destination is new in canary 2.4.2.102 (2026-12-26).
{% endhint %}

Duplicati does not bundle any tool, so the tool must be installed on the machine that runs the backup.

## How the commands are run

There is one option for each operation:

| Option | Operation | Example |
| --- | --- | --- |
| `--cmdline-list-command` | Lists the remote files | `tool list {path}` |
| `--cmdline-get-command` | Downloads a remote file | `tool download {remotepath} {localfile}` |
| `--cmdline-put-command` | Uploads a file | `tool upload {localfile} {remotepath}` |
| `--cmdline-delete-command` | Deletes a remote file | `tool delete {remotepath}` |
| `--cmdline-create-folder-command` | Creates the folder (optional) | `tool mkdir {path}` |

The first four options are required.

A command is split into arguments the way a command line is: spaces separate the arguments, double quotes keep spaces in one argument, and `\"` is a literal quote. The first argument is the program. Duplicati starts the program itself, without a shell, so shell features such as pipes, `&&` and variables do not work. If you need them, write a script and use the script as the program.

These placeholders are filled in after the command is split, so a value is always one argument, even if it has spaces:

* `{path}`: the folder of the destination URL, the part after `cmdline://`
* `{remotename}`: the name of the remote file
* `{remotepath}`: the folder and the name of the remote file, joined with `/`
* `{localfile}`: the local file to upload from or download to

The list command can only use `{path}`, and the delete command cannot use `{localfile}`. Write `{{` and `}}` for literal braces.

{% hint style="warning" %}
On Windows, prefer a program (`.exe`) to a batch file (`.cmd` or `.bat`). Windows runs a batch file with `cmd.exe`, which reads characters such as `&` and `%` in the arguments.
{% endhint %}

## The output of the list command

The list command must write a JSON array to its output, with an object for each file. This is the format of `rclone lsjson`:

```json
[
  {"Name": "duplicati-20260101T000000Z.dlist.zip.aes", "Size": 1234, "ModTime": "2026-01-01T00:00:00Z"},
  {"Name": "subfolder", "IsDir": true}
]
```

`Name` is required. `Size` (in bytes), `ModTime` and `IsDir` are optional. A `ModTime` without a time zone is read as UTC.

## Exit codes

A command succeeds when it ends with exit code 0. Any other exit code fails the operation, and the error output of the command is shown in the message. You can change this with two options:

* `--cmdline-success-exit-codes`: the exit codes of success, separated by commas. The default is `0`.
* `--cmdline-missing-exit-codes`: the exit codes that mean that the folder or the file does not exist. From the list command, they mean that the folder is missing, so Duplicati can run the create folder command. From the download and delete commands, they mean that the file is missing.

The list command has the time limit of `--list-timeout`, and the delete and create folder commands have the time limit of `--short-timeout`. Uploads and downloads have no time limit. When a command is stopped, the programs it started are stopped too.

## URL format for Commandline

```
cmdline://<folder>
  ?cmdline-list-command=<command>
  &cmdline-get-command=<command>
  &cmdline-put-command=<command>
  &cmdline-delete-command=<command>
```

As with other options in the URL, the commands must be URL encoded. On the command line, you can give them as options instead:

```sh
duplicati-cli backup "cmdline://backups/laptop" /home/user/Documents \
  --cmdline-list-command="mytool ls --json {path}" \
  --cmdline-get-command="mytool cp remote:{remotepath} {localfile}" \
  --cmdline-put-command="mytool cp {localfile} remote:{remotepath}" \
  --cmdline-delete-command="mytool rm remote:{remotepath}"
```

If a storage service is supported by [Rclone](rclone-destination.md), the Rclone destination is usually simpler to set up.
