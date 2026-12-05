---
description: This page describes the Duplicati ServerUtil helper program
---

# ServerUtil

The ServerUtil executable is a helper program that can interact with a running Duplicati [Server](../server.md) instance. The main use-case for this program is to allow scripted or programmatic interactions with the server, without resorting to loading the web UI.

The ServerUtil is a replacement for a contributed [duplicati\_client](https://github.com/Pectojin/duplicati-client) script that is no longer maintained. Both approaches work by accessing the Duplicati server API and issuing the same requests as the user interface would otherwise do.

The ServerUtil binaries are called `Duplicati.CommandLine.ServerUtil.exe` on Windows and `duplicati-server-util` on Linux and MacOS.

## Handling login

The ServerUtil needs to authenticate with the Server, which requires a connection url and a password. To avoid needing this, the ServerUtil will attempt to read the [Server database](../../detailed-descriptions/database-and-storage/the-server-database.md) and obtain information from there. If this succeeds, the ServerUtil will automatically configure an authenticated session with the server, without needing additional input.

By default, the ServerUtil will look for the database at the default path for the current user context, meaning that if you run Duplicati as a service, you should invoke ServerUtil as Administrat/root. If the default database path is not correct, you can specify the database path for each command with:

```
duplicati-server-util login --server-datafolder=<database folder path>
```

If the database is encrypted, write protected, or in some other way inaccessible, the caller needs to provide both the url and the password on the commandline.

If the tool is intended to be invoked from a script, it is possible to secure a [refresh token](../../technical-details/server-authentication-model.md) by calling the login command:

```
duplicati-server-util login --password=<password> --hosturl=<hosturl>
```

This will cause the ServerUtil to store a refresh token in the settings file, such that future operations do not need the password (but will still need the hosturl). To safeguard the token, it is possible to provide `--settings-encryption-key=<key>` that will encrypt the settings file. The [secret provider](../../detailed-descriptions/security-and-secrets/using-the-secret-provider/) can be used to further secure this key, or can be used to provide the password on the commandline.

To revoke the stored refresh token, run the logout command with the host url:

```
duplicati-server-util logout --hosturl=<hosturl>
```

## Working with backups

To show the backups currently configured, run the `list-backups` command:

```
duplicati-server-util list-backups
```

Each backup configuration has a name and an ID associated with it. All operations that work on one or more backups will accept either the ID or the name the backup has in the server (case insensitive). Using the ID is preferred as that is stable across backup renames, but the name may be more convenient.

Once you know the name or ID of a backup configuration, you can schedule the backup:

```
duplicati-server-util run <backup id or name>
```

This will put the backup into the running queue and start the backup as soon as the queue is empty.

With the backup ID or name, it is also possible to export the backup configuration for later use:

```
duplicati-server-util export <backup id or name> --encryption-passphrase=<passphrase>
```

This will export the configuration to a local file, encrypted with [AESCrypt](sharpaescrypt.md). If you do not supply a passphrase, the exported configuration will not include the passphrase or storage credentials. Use `--export-passwords=true` to force export the passwords to a plain-text file.

You can later import a backup that was previously exported with the command:

```
duplicati-server-util import <filename> <passphrase>
```

Note that this will create a new backup with the same configuration, so make sure you have removed the previous backup configuration first.

Add `--expand-env-vars` to replace `%VAR%` environment variables in the configuration with the values they have on the server. This allows an exported configuration to be used as a template for several machines, for example with a destination path such as `s3://backups/%COMPUTERNAME%`. A variable that is not defined on the server is left as it is.

To change parts of an existing backup without exporting and importing it, use the `update-backup` command with a JSON file that holds only the parts to change:

```
duplicati-server-util update-backup <backup id or name> <file>
```

The file can have a `Backup` and a `Schedule` object. Each property given under `Backup` or `Schedule` replaces the current value, and anything not mentioned is kept. Entries under `Backup.Settings` set the named option, and a `null` value removes it. `"Schedule": null` removes the schedule. For example, this file changes the volume size and removes `--list-verify-uploads`:

```json
{
  "Backup": {
    "Settings": {
      "--dblock-size": "80mb",
      "--list-verify-uploads": null
    }
  }
}
```

If `Backup.Settings` is an array instead of an object, it replaces all the options of the backup.

From canary 2.4.1.103 and stable 2.4.1.1, the server API also keeps the fields that a request to save a backup leaves out, such as the operation type, destination, filters, tags and schedule. Before, a client that sent only some fields cleared the rest. A field that is sent, even if empty, is applied as before.

To delete a backup configuration, run:

```
duplicati-server-util delete <backup id or name>
```

The delete is queued in the server like other tasks. By default only the configuration is removed; add `--delete-local-db` to also delete the [local database](../../detailed-descriptions/database-and-storage/the-local-database.md), and `--delete-remote-files` to also delete the backup data on the destination. A running backup is not deleted unless `--force` is given.

## Pausing and resuming the server

A common use for the ServerUtil is to pause and resume the server, which can be done to avoid running backups during peak hours. To pause at the same times every day or week, the server can also [pause itself on a schedule](../../detailed-descriptions/configuration-and-management/scheduling-and-running-backups-in-order.md#pausing-the-server-at-set-times). To pause the server, invoke the ServerUtil with a [duration value](../../technical-details/option-formats.md#timespans-timestamps-and-durations):

```
duplicati-server-util pause 5m
```

This will cause the scheduler to pause and not issue new backups until 5 minutes has passed. If no duration is passed, the server will pause until resumed.

To resume the server, run the following command:

```
duplicati-server-util resume
```

## Checking the server state

The `health` command calls the server health endpoint and prints "Server is healthy" (exit code `0`) or "Server is unhealthy" (exit code `1`), which makes it usable for monitoring scripts:

```
duplicati-server-util health
```

The `status` command prints the server state (running or paused), the active task, and the scheduled tasks:

```
duplicati-server-util status
```

Add `--json` to any command to get the output as JSON instead of text.

## Exporting a log

From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, the `export-log` command writes all the entries of a log to a JSON file, such as to attach a log to a bug report:

```
duplicati-server-util export-log job "My backup"
duplicati-server-util export-log remote 1 --output remote.json --overwrite
duplicati-server-util export-log stored
```

The first argument picks the log:

* `job`: the results of the runs of a backup.
* `remote`: the requests a backup made to its destination.
* `stored`: the errors and warnings stored by the server. This log takes no backup.

For `job` and `remote`, give the ID or the exact name of the backup, in any case. The file is written to `--output`, or by default to a file named after the log and the time, such as `duplicati-job-log-backup-1-20261206T101500.json`, in the current folder. An existing file is only replaced with `--overwrite`. The entries are written as the server returns them, newest first. The live log cannot be exported.

## Giving AI agents access with MCP

When the [MCP endpoint](../../detailed-descriptions/automation-and-integration/using-duplicati-with-ai-agents-mcp.md) is enabled on the server, the ServerUtil can issue, list and revoke the access tokens that AI agents use to connect:

```
duplicati-server-util issue-mcp-token --name=<name> --level=<Read|Backup|Restore> --backup=<backup id or name> --expires-in=90D
```

```
duplicati-server-util list-mcp-tokens
```

```
duplicati-server-util revoke-mcp-token <token id or name>
```

The issued token is printed once and cannot be retrieved again. For agents that start MCP servers as local commands, such as Claude Desktop, the `mcp` command runs a bridge on standard input and output that forwards to the MCP endpoint. It reads the token from the environment variable `DUPLICATI_MCP_TOKEN` or from a file given with `--token-file`:

```
duplicati-server-util mcp --hosturl=<hosturl>
```

Without a token, the bridge logs in like the other commands, which gives the agent full access. See [Using Duplicati with AI agents (MCP)](../../detailed-descriptions/automation-and-integration/using-duplicati-with-ai-agents-mcp.md) for the details.

## Connecting to a server with HTTPS

If the server uses a certificate that is not trusted by the operating system, pass the SHA1 hash of the certificate with `--host-cert=<hash>`. The options `--insecure` (or `--host-cert=*`) accept any certificate and should only be used for testing. Use `--ignore-revocation-failure` if the certificate revocation status cannot be checked.

## Changing the Server password

As explained in the section on the [access password](../../detailed-descriptions/configuration-and-management/duplicati-access-password.md), it is possible to use the ServerUtil to change the password. In the general case, this can be done with access to the [server database](../../detailed-descriptions/database-and-storage/the-server-database.md), but in some cases it requires knowing the previous password. Change the password with the command:

```
duplicati-server-util change-password <new password>
```

From canary 2.4.1.101 and stable 2.4.1.1, changing the password also revokes access that is already granted: the signing keys of the [refresh and access tokens](../../technical-details/server-authentication-model.md) are replaced, so all existing logins and tokens stop working. In earlier versions, restart the Server with `--webservice-reset-jwt-config=true` to revoke them, as explained in the [Server](../server.md#configuring-the-server-password) section.

## Issuing a "forever token"

The "`issue-forever-token`" command was added to Duplicati beta 2.1.0.3 and canary 2.1.0.102.

All requests to the Duplicati server needs to be authenticated with a valid token. Usually the token is obtained by providing the password to the server and receiving a token in the response. For some advanced setups, especially when running Duplicati behind an authenticated proxy server. In such a setup, the Duplicati password is an unwanted "double authentication".

In a setup where there is another layer of authentication, it is possible to issue a token that last 10 years, significantly longer than the 15 minutes regular tokens last. To prevent unintended usage of the feature, it requires three steps to configure:

* Stop Duplicati and start `duplicati-server` with `--webservice-enable-forever-token=true`
* Run the command: `duplicati-server-util issue-forever-token`
* Stop Duplicati and start without `--webservice-enable-forever-token`

The commandline option `--webservice-enable-forever-token` toggles the ability to issue the token. The API is implemented such that it will only issue a single token pr. server start.

Once the API is enabled, the `server-util` can call the API and obtain the single token. If something goes wrong, you can restart the Server and try again.

Once the token is obtained, it is **important** to remove the `--webservice-enable-forever-token` again, so regular users cannot issue such a token.

With the token in hand, configure the proxy to attach the header to each request:

```
Authorization: Bearer <token>
```

With this header present, all requests to Duplicati will be authenticated. If you need to revoke a forever token, start the server once with `--webservice-reset-jwt-config` which will immediately invalidate any issued token.
