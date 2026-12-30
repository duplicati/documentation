---
description: This page describes how to use Duplicati with Linux
---

# Using Duplicati with Linux

Before you can install Duplicati, you need to decide on three different parameters:

* The type you want: [GUI](../../duplicati-programs/trayicon.md), [Server](../../duplicati-programs/server.md), [Agent](../../duplicati-programs/agent.md), [CLI](../../duplicati-programs/command-line-interface-cli.md).
* Your package manager: `apt`, `yum` or something else.
* Your machine CPU type: x64, Arm64 or Arm7

## Deciding on type

To use Duplicati on Linux, you first need to decide which kind of instance you want: GUI (aka [TrayIcon](../../duplicati-programs/trayicon.md)), [Server](../../duplicati-programs/server.md), [Agent](../../duplicati-programs/agent.md), [CLI](../../duplicati-programs/command-line-interface-cli.md)). The section on [Choosing Duplicati Type](choosing-duplicati-type.md) has more details on each of the different types.

## Determine package manager

Next step is checking what Linux distribution you are using. Duplicati supports running on most Linux distros, but does not yet support FreeBSD.

If you are using a Debian-based operating system, such as Ubuntu or Mint, you can use the `.deb` package, and for RedHat-based operating system, such as Fedora or SUSE, you can use the `.rpm` packages.

For other operating systems you can use the `.zip` package, or check if your package manager already carries Duplicati.

## Determine CPU architecture

Finally you need to locate information on what CPU architecture you are using:

* x64: 64bit Intel or AMD based CPU. This is the most common CPU at this time.
* Arm64: 64bit ARM based CPU. Used in Raspberry Pi Model 4 and some Laptops and Servers.
* Arm7: 32bit ARM based CPU. Used in Raspberry Pi Model 3 and older, and some NAS devices.

## Installing the package

Once you have decided on the (type, distro, cpu) combination you are ready to download the package. The full list of packages can be obtained via the main [download page](https://duplicati.com/download), and then clicking "Other versions". Refer to the [installation page](../../getting-started/installation.md) for details on how to install the packages, or simply use the package manager in your system.

## Using the TrayIcon

For users with a desktop environment and no special requirements, the [TrayIcon](../../duplicati-programs/trayicon.md) instance is the recommended way to run Duplicati. If you are using either `.deb` or `.rpm` you should see Duplicati in the program menu, and you can launch it from there. If you do not see Duplicati in the program menu, you can start it with:

```
duplicati
```

When running the TrayIcon in a user context, it will create a folder in your home folder, typically `~/.config/Duplicati` where it stores the local databases and the Server database with the backup configurations.

## Using the Server

The [Server](../../duplicati-programs/server.md) is a regular executable and can simply be invoked with:

```
duplicati-server
```

When invoked as a regular user, it will use the same folder, `~/.config/Duplicati`, as the [TrayIcon](../../duplicati-programs/trayicon.md) and share the configuration.

Besides the configuration listed below, it is also possible to run [Duplicati in Docker](using-duplicati-from-docker.md).

### Using Server as a Service

If you would like to run the Server as a service the `.rpm` and `.deb` packages includes a regular systemd service. If you are installing from the `.zip` package, you can grab the [service file from the source code](https://github.com/duplicati/duplicati/tree/master/ReleaseBuilder/Resources/debian/systemd) and install it manually on your system.

If you need to pass options to the server, edit the settings file at `/etc/default/duplicati` (`.deb` packages) or `/etc/sysconfig/duplicati` (`.rpm` packages). Make sure you only edit the configuration file and not the service file as it will be overwritten when a new version is installed. From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1, the packages install the settings file so only `root` can read it (mode `600`), also when an existing file is kept in an upgrade, and the file has a note not to put passwords or other secrets in `DAEMON_OPTS`, as the options are on the command line of the service, where any local user can read them. The settings file should look something like this:

```
# Defaults for duplicati initscript
# sourced by /etc/init.d/duplicati
# installed at /etc/default/duplicati by the maintainer scripts

#
# This is a POSIX shell fragment
#

# Additional options that are passed to the Daemon.
DAEMON_OPTS=""
```

You can use `DAEMON_OPTS` to pass arguments to `duplicati-server`, such as `--webservice-port=<port>` or `--server-datafolder=<path>`.

{% hint style="danger" %}
Do not put `--webservice-password` or other secrets in `DAEMON_OPTS`. The options become part of the commandline of the service process, and on Linux any local user can read the commandline of any process (with `ps` or from `/proc/<pid>/cmdline`). The settings file is also readable by all users by default. Since the service runs as `root` and backups can run scripts, anyone who knows the password can run commands as `root`.

Earlier versions of this page suggested setting the password this way. If you did so, follow the [steps below](using-duplicati-with-linux.md#if-the-password-was-set-in-daemon_opts).
{% endhint %}

#### Setting the password for the service

The password is stored (hashed) in the [server database](../database-and-storage/the-server-database.md), so it only needs to be set once and never needs to be given to the service. After the service is started (see below), set the password with [ServerUtil](../../duplicati-programs/command-line-interface-cli-1/serverutil.md), which asks for the new password without showing it:

```sh
sudo duplicati-server-util change-password
```

Do not give the password as an argument to the command, as that would briefly expose it in the same way. If ServerUtil cannot find the database of the service, add `--server-datafolder=/root/.config/Duplicati` (or the folder you configured). You can also use the [signin link from the logs](../configuration-and-management/duplicati-access-password.md#temporary-signin-token) and pick a password in the user interface. See the [access password](../configuration-and-management/duplicati-access-password.md) page for details.

#### If the password was set in DAEMON\_OPTS

If the settings file contains `--webservice-password`, treat that password as known to every user with an account on the machine:

1. Remove the `--webservice-password` option from `DAEMON_OPTS` in the settings file.
2. Restrict the settings file, so only `root` can read it: `sudo chmod 600 /etc/default/duplicati` (or `/etc/sysconfig/duplicati`). From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1, the packages do this when they are installed or upgraded.
3. Restart the service with `sudo systemctl restart duplicati.service`.
4. Set a new password with `sudo duplicati-server-util change-password`. Do not reuse the old password. From canary 2.4.1.101 and stable 2.4.1.1, this also invalidates all existing logins and issued tokens; on older versions, also start the server once with `--webservice-reset-jwt-config=true`.
5. If other users have access to the machine, review the backup configurations and the logs for changes you did not make, such as unknown backups or `--run-script-before` options.

To enable the service to auto-start, reload configurations, start the service and report the status, run the following commands:

```sh
sudo systemctl enable duplicati.service
sudo systemctl daemon-reload
sudo systemctl start duplicati.service  
sudo systemctl status duplicati.service
```

The server is now running and will automatically start when you restart the machine.

**Note:** the service runs in the `root` user context, so files will be stored in `/root/.config/Duplicati` on most systems, but in `/var/lib/Duplicati` on other systems. Use the `DAEMON_OPTS` to add `--server-datafolder=<path to storage folder>` if you want a specific location.

{% hint style="warning" %}
Starting with version 2.3.1.0, the server refuses to use a data folder that is readable by other users. If you point `--server-datafolder` to a folder you created yourself, lock it down with `sudo duplicati-configure secure-datafolder --for-service --datafolder=<path>`, see [limited access to the database folder](../database-and-storage/the-server-database.md#limited-access-to-the-database-folder).
{% endhint %}

To check the logs (and possibly obtain a signin link), the following command can usually be used:

```sh
sudo journalctl --unit=duplicati
```

#### Linux systemd service and supplementary groups

When Duplicati runs under a dedicated service account on Linux, systemd does not automatically include that user's supplementary groups. If you add the service account to additional groups (for example, to access NFS or Samba shares) you should explicitly configure the unit file so systemd grants those memberships when the service starts.

To supply the groups, use the edit functionality:

```bash
sudo systemctl edit duplicati.service
```

Then edit the file and add the supplementary groups:

```
[Service]
SupplementaryGroups=group1 group2
```

When you save and exit, an override file will be created, typically in `/etc/systemd/system/duplicati.service.d/override.conf` . This method ensures that a package upgrade does not erase your edits.

Finally reload and restart the service so the new group membership takes effect:

```sh
sudo systemctl daemon-reload
sudo systemctl restart duplicati
```

## Using the Agent

With the [Agent](../../duplicati-programs/agent.md) there is a minimal setup required, which is to register the machine with the Duplicati Console. When installing either the `.rpm` or `.deb` packages, it will automatically register the `duplicati-agent.service` for startup. If you are using the `.zip` installation, you can find the [agent service in the source code](https://github.com/duplicati/duplicati/tree/master/ReleaseBuilder/Resources/debian/systemd) and manually register it:

```sh
sudo systemctl enable duplicati-agent.service
sudo systemctl start duplicati-agent.service 
```

When the Agent starts, it will emit a registration link to the log, and you can usually see it with the following command:

```sh
sudo journalctl --unit=duplicati-agent
```

If you are using a [pre-authenticated link](../../duplicati-programs/agent.md#registering-the-machine), you can run the following command to activate the registration:

```sh
duplicati-agent register "<pre-authorized url>"
```

After registration is complete, restart the service to pick up the new credentials:

```sh
sudo systemctl restart duplicati-agent
```

## Using the CLI

Using the CLI is simply a matter of invoking the binary:

```sh
duplicati-cli help
```

Since the CLI also needs a local database for each backup, it will use the same location as [described for the Server](using-duplicati-with-linux.md#using-the-server) above to place databases. In addition to this, it will keep a small file called `dbconfig.json` in the storage folder where it maps URLs to databases. The intention of this is to avoid manually specifying the `--dbpath` parameter on every invocation.

If you specify the `--dbpath` parameter, it will not use the `dbconfig.json` file and it will not store anything in the local datafolder.

## Using the support programs

Each package of Duplicati contains a number of support utilities, such as the [RecoveryTool](../../duplicati-programs/command-line-interface-cli-1/recoverytool.md). Each of these can be invoked from the commandline with a `duplicati-*` name and all contain built-in help. For example, to invoke [ServerUtil](../../duplicati-programs/command-line-interface-cli-1/serverutil.md), run:

```sh
duplicati-server-util help
```

## Handling locked files

By default, Duplicati will honor Linux advisory locking and refuse to open files that are locked. The logic for this is that it is not guaranteed that reading the file while it is locked, will result in a useful file when restored. However, many Linux applications ignore the locks because the default file operations ignores them as well. If you prefer that Duplicati ignores locked files, and just reads what it finds, you can set the advanced option:

```
--ignore-advisory-locking=true
```
