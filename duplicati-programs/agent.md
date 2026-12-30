---
description: This page describes the Agent executable
---

# Agent

The Duplicati Agent is one of the primary ways to run Duplicati, similar to the [Server](server.md) and [TrayIcon](trayicon.md). The Agent can be deployed in settings where there is no desktop or user interaction is not desired. The Agent needs to connect to a remote control destination from where it can be controlled, and due to this, the Agent employs a number of additional settings that prevents applications from running on the same machine to interact with the Agent.

{% hint style="info" %}
The Agent requires an Enterprise plan
{% endhint %}

A benefit from using the Agent is that it will only communicate over TLS encrypted connections and does not require you to manually handle the configuration of [certificates for the Server](server.md#ssl-tls-support).

The Agent binary is called `Duplicati.Agent.exe` on Windows and `duplicati-agent` on Linux and MacOS.

## Registering the machine

When the Agent starts for the first time, it will attempt to register with the Duplicati Console. To do this, it will open a browser window where the user can accept the registration and add the machine to their account. If the Agent needs to be registered without user interaction, a pre-authorized link can be generated on the [Duplicati Console registration page](https://app.duplicati.com/app/machines/links):

<figure><picture><source srcset="../.gitbook/assets/console-links-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-links-list-light.png" alt="The Links page in the Duplicati Console"></picture><figcaption><p>The Duplicati Console with a pre-authorized link</p></figcaption></figure>

You can use the "Download" button to download a `preload.json` file that configures the Agent to connect to the console. Simply place the file in the installation directory and restart the Agent and it will connect to the console. The file can be deleted after the Agent has restarted.

### Manually configuring the Agent

If you prefer a manual registration, use the "Copy" button to copy the link to the clipboard, then to register the Agent, run the following command:

```sh
duplicati-agent run \ 
  --agent-registration-url="<copied-url>" \
  --agent-register-only
```

This will cause the Agent to register using the token from the url and the `--agent-register-only` option will cause it to exit after registration has completed. If the Agent is already registered, it will simply exit.

The `register` command does the same in a shorter form:

```sh
duplicati-agent register "<copied-url>"
```

The `register` command also accepts `--agent-settings-file`, `--agent-settings-file-passphrase`, `--secret-provider` and `--secret-provider-pattern`.

To remove the registration information, use the command:

```
duplicati-agent clear
```

After the settings are cleared, the agent can be registered again.

The Agent settings are stored in a file called `agent.json` in the same folder where the [Server database](../detailed-descriptions/database-and-storage/the-server-database.md) is stored. The file path can be supplied with `--agent-settings-file` and the file can be encrypted with the setting `--agent-settings-file-passphrase`.

To protect the settings file passphrase, it is possible to use the [secret provider](../detailed-descriptions/security-and-secrets/using-the-secret-provider/).

From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1, the Agent also encrypts the values in the settings file when no passphrase is given, if the default secret provider can store secrets. It creates a random key and stores it in the provider as the secret `duplicati-agent-settings-key`. For now this works on Windows, as the other operating systems usually have no key store for a service that runs without a desktop. If the settings file is already encrypted and the provider has no key for it, no new key is created, as it could not read the file.

## Configuring the hosted server

The Agent is not intended to be accessible locally and for that reason, it is locked down with a number of settings. If you need to configure the Server, most of the options can be given to the Agent and passed on to the server. This includes `--webservice-port` and `--settings-encryption-key`.

The hosted agent server will use the port `8210` by default, to not clash with the regular Duplicati instance on port `8200`.

## Opening the hosted server for local access

To make the hosted server fully accessible from the local machine that it is running on, add the following settings:

```
duplicati-agent run \
  --disable-pre-shared-key \
  --webservice-api-only=false \
  --webservice-password=<password>
```

The first option, `--disable-pre-shared-key`, will disable the random key that is required for all requests to the webserver. This key is a random value that is generated on each start, and only kept in memory, preventing any requests to the Duplicati API.

The second option, `--webservice-api-only=false` will enable the access to the static `.html`, `.css`, and `.js` files that provide the UI.

The last option sets the UI password, which would otherwise be a randomly generated password.

{% hint style="warning" %}
Commandline arguments can be read by other users on the machine, so only pass `--webservice-password` on the commandline for a short test on a machine you control. For a permanent setup, and always when the Agent runs as a service, place the option in the `args` section for `agent` in a [preload.json](../detailed-descriptions/configuration-and-management/preload-settings.md) file that only `root`/Administrator can read, so the password does not show up in the process commandline.
{% endhint %}

You may also want to re-enable the signin tokens with `--webservice-disable-signin-tokens=false`.

## Options for the run command

The `run` command accepts these options:

| Option | Default | Description |
| --- | --- | --- |
| `--agent-registration-url` | `https://api.duplicati.com/remotecontrol/register` | The url used to register the Agent. |
| `--agent-settings-file` | `agent.json` in the data folder | The file to use for the Agent settings. |
| `--agent-settings-file-passphrase` | | The passphrase for the Agent settings file. |
| `--agent-register-only` | `false` | Register the Agent, then exit. |
| `--webservice-interface` | `loopback` | The interface the hosted server listens on. |
| `--webservice-port` | `8210` | The port the hosted server listens on. |
| `--webservice-password` | random | The password for the hosted server. If it is not set, or set to `random`, a random value is used. |
| `--keep-webservice-password` | `false` | Do not assign a random password on startup if no password is given. |
| `--webservice-allowed-hostnames` | `127.0.0.1` | The allowed hostnames for the hosted server. |
| `--webservice-api-only` | `true` | Only allow API access to the hosted server. |
| `--webservice-disable-signin-tokens` | `true` | Disable signin tokens for the hosted server. |
| `--webservice-reset-jwt-config` | `true` | Reset the JWT configuration on startup. |
| `--disable-pre-shared-key` | `false` | Disable the pre-shared key that prevents outside access to the hosted server. |
| `--settings-encryption-key` | | The encryption key for the server database. |
| `--disable-db-encryption` | `false` | Disable the database encryption. |
| `--disable-default-secret-provider` | `false` | Disable the default secret provider. |
| `--secret-provider` | | The [secret provider](../detailed-descriptions/security-and-secrets/using-the-secret-provider/) to use. |
| `--secret-provider-cache` | `None` | The secret provider cache level: `None`, `InMemory` or `Persistent`. |
| `--secret-provider-pattern` | `$` | The secret provider pattern. |
| `--server-datafolder` | | The data folder for the database and configuration. |
| `--portable-mode` | | Use portable mode for locating the database and storing configuration, see [storing data in different places](server.md#storing-data-in-different-places). |
| `--allow-insecure-datafolder` | `false` | Allow a data folder in a shared location without restricted permissions. Available from Duplicati 2.4.0.0. |
| `--windows-eventlog` | | Write log messages to the Windows event log with this source name. The source is created if it does not exist. |
| `--reduced-reporting` | | Switch reduced reporting on or off for this machine, so every report leaving it carries log message ids only. A value enforced by the console cannot be switched off. If not given, the stored setting is kept. Available from Duplicati 2.4.0.1. |

## WindowsService support

The `Duplicati.WindowsService.exe` installer can also install the Agent as a service:

```
Duplicati.WindowsService.exe INSTALL-AGENT <options>
```

Note that since the Agent cannot open a browser from within the service context, it will instead emit the link that is used to claim the Agent in the Windows Event Log. You need to find the link from there and open it in a browser to claim the machine. Alternatively, use the [method outlined above to register the machine](agent.md#registering-the-machine), but beware that you need to run in the same context as the service, or the `agent.json` file will be placed in another folder.

{% hint style="info" %}
The Agent installer does not work in Duplicati 2.1.0.5 or older, due to incorrectly passed commandline argument order. Use a later version to get the Agent running as a service.
{% endhint %}

Similarly, you can uninstall the Agent service with:

```
Duplicati.WindowsService.exe UNINSTALL-AGENT
```

## Linux service

On Linux-based installations, the Agent installer will create the service files, which can be used to automatically start and run the Agent:

```
sudo systemctl enable duplicati-agent.service
sudo systemctl daemon-reload
sudo systemctl start duplicati-agent.service  
sudo systemctl status duplicati-agent.service
```

As is common for other services, additional start parameters can be added to the `DAEMON_OPTS` variable in `/etc/default/duplicati-agent` (`.deb` packages) or `/etc/sysconfig/duplicati-agent` (`.rpm` packages).

{% hint style="danger" %}
Do not put `--webservice-password` or other secrets in `DAEMON_OPTS`. The options become part of the commandline of the service process, which any local user can read, and the settings file is readable by all users by default. Since the Agent runs as `root`, anyone who knows the password of an opened hosted server can run commands as `root`.
{% endhint %}

Note that when running the service, the Agent does not have access to the desktop environment (if one even exists) and it cannot open the registration url in the browser. Instead, it will emit a url in the system logs that you need to open to register the machine. Alternatively, use the [method outlined above to register the machine](agent.md#registering-the-machine), but beware that you need to run in the same context as the service, or the `agent.json` file will be placed in another folder.

## MacOS support

When installing on MacOS, the packages will register a launchagent that will start the Agent on each login. The assumption here is that the desktop context contains a browser, so the Agent will open the registration url in the default browser.

To use a pre-authenticated url, use the [method outlined above to register the machine](agent.md#registering-the-machine), and then restart the service to have it pick up the updated `agent.json` file.
