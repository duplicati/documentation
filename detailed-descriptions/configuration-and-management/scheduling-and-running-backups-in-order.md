---
description: >-
  This page describes how to run backups after each other, how to start all
  backups at once, and the options that control when scheduled backups run
---

# Scheduling and running backups in order

Each backup in Duplicati can have its own schedule, as described in [Set up a backup in the UI](../../getting-started/set-up-a-backup-in-the-ui.md#id-4.-schedule). From Duplicati 2.4.1.103, backups can also be started after each other, all backups can be started at once with an action for when they are done, and a few options control what happens with scheduled runs that are late, too close together, or skipped on battery power. From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, a backup can also wait for its drive or for a connection that is not metered, run when its drive is connected, and transfer less at times of the day, and the server can be paused at set times.

All backups on a server share one queue. By default only one task runs at a time, and a backup that is started while another task runs waits in the queue until the earlier tasks are done. From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, a restore goes before the backups and other tasks that are waiting, after the restores that were queued before it, so a restore does not wait for a long line of backups. The task that is running is not stopped. The server can also be set to [run several tasks at the same time](#running-several-tasks-at-the-same-time).

## Running several tasks at the same time

From canary 2.4.2.101 (2026-12-18), the server can run more than one task from the queue at the same time. Set the number on the "Settings" page under "Tasks that run at the same time". It is stored in the `max-concurrent-tasks` server setting, and the default is 1, which runs one task at a time as before. A larger number lets backups that do not depend on each other finish sooner, for example backups to different destinations, at the cost of more load on the computer, the disks and the network.

The queue still decides which task starts next. When a place is free, the first task in the queue that can run is started:

* Two tasks for the same backup never run at the same time, and neither do two tasks that use the same local database. A later task for another backup can start before them.
* A task that does not belong to a backup and does not use a local database runs alone, and the tasks after it wait until it is done.
* A backup that runs after another backup is queued when that backup finishes, as before, so it never runs at the same time as the backup it follows.

From canary 2.4.2.102 (2026-12-26), the upload and download limits set for the server are shared by the running tasks, so the tasks together stay within the limit. Before that version, the limits apply to each running task on its own, so tasks that run at the same time can together use more than the limit. A limit set on a single backup still applies to that backup, and the lower of the two is used.

Pausing the server pauses every running task, and no new task is started until the server resumes.

## Running a backup after another backup

A backup can be set to start each time another backup finishes. This is useful when a backup depends on the result of another one, for example a backup that copies a database dump made by a script in another backup, or when backups to the same destination should not run at the same time.

To set it up, edit the backup that should run second, and go to the "Schedule" step. Under "Run after another job", pick the backup it should follow.

<figure><picture><source srcset="../../.gitbook/assets/ngclient-schedule-run-after-dark.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/ngclient-schedule-run-after-light.png" alt=""></picture><figcaption><p>Running a backup after another backup</p></figcaption></figure>

By default, the backup only starts when the other backup completes with a success or a warning. Turn on "Also run when that job fails or is stopped" to start it after every run, whatever the result.

The backup is started in addition to its own schedule. To run it only after the other backup, turn off its own schedule. If the backup it follows is disabled or has no schedule, the backup only runs after it when the other backup is started manually, and the "Schedule" step shows a warning about this.

Some details to be aware of:

* Chains are supported: backup C can run after B, which runs after A.
* Several backups can run after the same backup. They are queued in turn when it finishes.
* A backup cannot run after itself, and a setting that would form a loop, such as A after B and B after A, is refused when the backup is saved.
* A backup that is disabled is not started by the backup it follows.
* The setting is not kept when a backup is [exported](import-and-export-backup-configurations.md), as the backup it refers to may not exist on the server the file is imported on.

## Running a group of backups on one schedule

From canary 2.4.2.102 (2026-12-26) and beta 2.4.2.2, backups can be put in groups with tags, and the backups of a group can be started together. From canary 2.4.2.102 (2026-12-26), a group can also have a schedule that runs all its backups. The schedule of a group is not in beta 2.4.2.2.

To put a backup in a group, edit it and add a tag under "Backup tags" in the "General" step. Type the tag and press Enter. Backups with the same tag form a group, and a backup with several tags is in each of the groups. A tag cannot start with `ID=`.

On the home page, choose "Tags" next to "List" and "Details" to see the backups by group. Backups without a tag are listed outside the groups. Each group has these buttons:

* **Run group** queues the backups of the group now, in the order they were created. Backups that are disabled, running or already in the queue are left out.
* **Add schedule** is shown when the server supports schedules for groups. It sets a schedule for the group, with the same fields as the schedule of a backup. When the schedule is due, the backups of the group are queued in the order they were created. With **Edit schedule** the schedule is changed or deleted.

Some details to be aware of:

* A group schedule is in addition to the schedule of each backup. A backup that has its own schedule and is in a group with a schedule runs on both.
* The backups of a group are queued in turn. If the server is set to [run several tasks at the same time](#running-several-tasks-at-the-same-time), they can run together. The schedule moves to its next time when all the runs it queued are done.
* From canary 2.4.2.102 (2026-12-26), the old user interface has the same functions: comma-separated tags when editing a backup, and "Group by tag" on the home page.

## Starting all backups

The home page has a "Start all" button that queues every enabled backup at once. When clicked, a dialog lists the backups, all of them picked. Remove the ones that should not run, and click the button to start the rest. They are queued in the order they are listed.

<figure><picture><source srcset="../../.gitbook/assets/ngclient-start-all-dark.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/ngclient-start-all-light.png" alt=""></picture><figcaption><p>Starting all backups, and choosing what to do when they are done</p></figcaption></figure>

### Shutting down or restarting when the queue is empty

The "Start all" dialog can also choose what the server does once the queue has run empty:

* **Do nothing**: the default.
* **Shut down the computer**.
* **Restart the computer**.
* **Run the script from the settings**: runs the script set on the "Settings" page, see below.

Only the actions that the server is allowed to perform on the computer are listed. Shutting down and restarting require that Duplicati runs with permission to do so, such as when it runs as a service or as an administrator.

The action is performed once, when no task is running or queued, including backups that were started after another backup. It is kept in memory only, so it is dropped if the server restarts before the queue is empty. If the queue is already empty when the backups are started, nothing is done.

### The post-queue script

To run your own script when the queue is empty, for example to shut down the computer in your own way or to notify another system, enter the full path to the script under "Script to run after the queue" on the "Settings" page. The path is stored in the `post-queue-processing-script` server setting. The script runs on the computer where the Duplicati server runs, and only when "Run the script from the settings" is chosen in the "Start all" dialog. On Windows, use a program or a batch file.

The script is started with the environment variable `DUPLICATI__EVENTNAME` set to `QUEUE-COMPLETED`, so the same script can be shared with the [scripts of a backup](../automation-and-integration/scripts.md). If the script fails or returns a non-zero exit code, a notification is shown. A script that is still running after a while is left running, but is no longer waited for.

## Skipping the next run

To skip only the next scheduled run of a backup, without disabling it, click "More actions" on the backup on the home page and choose "Skip next run". The schedule moves past the next run, and the backup runs again at the time after that.

<figure><picture><source srcset="../../.gitbook/assets/ngclient-backup-actions-dark.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/ngclient-backup-actions-light.png" alt=""></picture><figcaption><p>The backup actions dialog with "Skip next run"</p></figcaption></figure>

To skip all scheduled runs until further notice, choose "Disable" in the same dialog instead. See [Running a backup](../../getting-started/running-a-backup.md).

## Options for scheduled runs

The options below change how the scheduler treats a backup. They are set as advanced options on the backup, or as global options in the "Settings" page to apply to all backups. They only affect scheduled runs; a backup started manually, by another backup, or from the command line always runs. The exception is `--run-when-destination-connected`, which starts runs of its own, see [Running a backup when its drive is connected](#running-a-backup-when-its-drive-is-connected).

The scheduler options are handled by the server, so they are no longer listed for the [command line](../../duplicati-programs/command-line-interface-cli.md), where they have no effect.

| Option | Description |
| ------ | ----------- |
| `--skip-missed-scheduled-backups` | By default, a scheduled run that was missed while Duplicati was not running, or while the machine was off or asleep, is started as soon as Duplicati notices it. With this option, such a run is skipped and the backup waits for its next scheduled time. A run counts as missed when its scheduled time is more than 10 minutes in the past. |
| `--min-time-between-scheduled-runs` | Skips a scheduled run if the last completed run of the backup finished less than this time ago, such as `2h`. This prevents a backup that runs longer than its interval from starting again right away. The skipped run is not queued later. |
| `--disable-on-battery` | Skips scheduled runs while the computer runs on battery power. If the power source is mains or unknown, the backup runs as usual. |
| `--run-skipped-on-ac-power` | Used together with `--disable-on-battery`. A scheduled run that was skipped on battery power is started once, as soon as the computer is no longer on battery power, provided the backup is still scheduled and enabled. Without this option, a skipped run waits for the next scheduled time. |
| `--postpone-on-metered-connection` | From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0. Postpones a scheduled run while the internet connection is metered, and runs it once when the connection is no longer metered. The connection is checked when the backup is due and then every minute. A backup to a local folder is not postponed, and if the operating system does not tell whether the connection is metered, the backup runs as normal. See [Metered connections](#metered-connections). |
| `--postpone-while-offline` | From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1. Postpones a scheduled run while the computer has no network connection, such as in a standby that turns the network off, and runs it once when the computer is connected again. The connection is checked when the backup is due and then every minute. A connection that only reaches the local network counts as a connection. A backup to a local folder is not postponed. With `--postpone-on-metered-connection` also set, a computer that comes back online on a metered connection keeps waiting. |
| `--postpone-until-destination-connected` | From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0. Postpones a scheduled run when the local folder the backup writes to is not available, such as when its drive is not connected, instead of letting the run fail. The run starts once when the folder becomes available; the folder is checked every 30 seconds. Only for a destination that is a local folder. |
| `--run-when-destination-connected` | From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0. Runs the backup each time the local folder it writes to becomes available, such as when its drive is connected. See [Running a backup when its drive is connected](#running-a-backup-when-its-drive-is-connected). |
| `--notify-before-scheduled-run` | From canary 2.4.2.100 (2026-12-12) and beta 2.4.2.1. Shows a notification this amount of time before a scheduled run starts, such as `15m`. See [Notification before a scheduled run](#notification-before-a-scheduled-run). |

A postponed run uses the settings the backup has when it runs. It is dropped if the backup is disabled, deleted, or loses its schedule while it waits. The postponement is written to the log, and no notification is shown.

### Metered connections

`--postpone-on-metered-connection` asks the operating system whether the connection is metered:

* On Windows, a connection set as metered, a roaming connection, or a connection over its data limit is metered. This needs Windows 10 version 2004 or later; on older versions the backup runs as normal.
* On Linux, the connection is metered when NetworkManager reports it as metered, including when it guesses so. Without NetworkManager, the state is not known and the backup runs.
* On macOS, a cellular connection, a Personal Hotspot, or a Wi-Fi network in Low Data Mode is metered.

### Notification before a scheduled run

With `--notify-before-scheduled-run=15m`, a notification with the name of the backup and its start time is shown 15 minutes before each scheduled run, so the computer can be kept on or the drive connected. It is shown in the user interface and by the [TrayIcon](../../duplicati-programs/trayicon.md).

Each run is announced once, and the notification replaces the one for the previous run of the same backup. A run that is already due when the server starts or the schedule is saved is not announced. The notification follows the schedule only, so a run that is announced can still be skipped or postponed by the other options.

## Notification when a backup has not completed for a while

A backup that fails is reported, but nothing is reported when a backup just stops running, such as when the server stays paused, the schedule was removed, or a run hangs and blocks the queue. From canary 2.4.2.102 (2026-12-26), the option `--notify-when-no-backup-for` tells when the last completed run of a backup is older than the time given, such as `3D`. Set it as an advanced option on a backup, or as a global option on the "Settings" page to apply it to all backups. The time should be longer than the time between two scheduled runs.

When the time has passed:

* A warning is shown in the user interface and by the [TrayIcon](../../duplicati-programs/trayicon.md).
* A report is sent by the [reports](../monitoring-and-notifications/sending-reports-via-email/README.md) that are set up for the backup (email, HTTP, Telegram and Jabber), as the report of a backup with the result `Fatal`. The filters for the result and the operation of each report apply. Scripts and metrics are not used.

The message is repeated each time the same amount of time has passed, until a run completes. Nothing is reported in these cases:

* After the computer was off or asleep, or the server was restarted, the backup gets an hour to run first, or the time in the option if that is shorter.
* The backup is running, or waits for another backup that is running. A run that has taken longer than the time in the option is reported.
* The backup is disabled.

Nothing can be reported while Duplicati is not running. To be told about a machine that is off, use a service outside the machine, such as the [Duplicati Console](../monitoring-and-notifications/sending-reports-via-email/monitoring-with-duplicati-console.md).

## Running a backup when its drive is connected

A backup to a removable drive can be set to run when the drive is connected, by setting `--run-when-destination-connected` on the backup. The destination folder is checked every 30 seconds, and the backup runs once each time the folder goes from not available to available. It then does not run again until the drive has been removed and connected again. A folder that is available when the server starts does not start a backup. The drive must not be removed while the backup runs.

The backup does not need a schedule for this. A disabled backup is not started, and `--disable-on-battery` still applies, but the other options for scheduled runs do not. When `--postpone-until-destination-connected` is also set, connecting the drive runs the backup once.

The folder is found as the backup finds it, so `--alternate-target-paths` and `--alternate-destination-marker` can be used to find the right drive when its drive letter changes. See [removable drives](../../backup-destinations/standard-based-destinations/file-destination.md#removable-drives-mostly-windows).

## Limiting how long a backup runs

A large backup, such as the first backup of a big source, can keep the other backups in the queue from running for a long time. Set `--max-backup-runtime` to stop the backup after it has run for a given time, such as `4h`. The backup then stops after the current file, as if it was stopped by the user, and is saved as a partial backup. The next run continues with the files that were not reached.

The volumes that are being made or uploaded when the time runs out are finished first, so the backup can run somewhat longer than the limit. A value without a unit is in seconds, and the default is no limit.

## Lowering the transfer limits at times of the day

From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, `--throttle-upload-schedule` and `--throttle-download-schedule` lower the upload and download limits at times of the day, such as during working hours. They are set as advanced options on a backup, as global options on the "Settings" page, or on the command line.

Write one or more windows separated by `;`, each as `[days] HH:mm-HH:mm=size`:

```
--throttle-upload-schedule="Mon-Fri 08:00-18:00=1MB; 22:00-06:00=10MB"
--throttle-download-schedule="Mon-Fri 08:00-18:00=5MB"
```

* The days are `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat` and `Sun`, as a list (`Mon,Wed`) or a range (`Mon-Fri`). They are the days a window starts on. Without days, a window applies every day.
* A window that ends before it starts runs past midnight, such as `22:00-06:00`.
* The times are the local time of the machine.
* The size is the limit per second, written as for [`--throttle-upload`](../../technical-details/option-formats.md#size-values). A size without a unit is in KB.

A window only lowers the limit: the lowest of `--throttle-upload` (or `--throttle-download`) and the windows that hold the current time applies. The limits are checked again every 15 seconds while a backup or restore runs, so the limit changes when a window starts or ends, and the log tells when it does. A schedule that cannot be read stops the operation before it starts, with an error that names the option.

## Transfer limits for a network

From canary 2.4.2.101 (2026-12-18), `--throttle-upload-networks` and `--throttle-download-networks` set the limits for the network the computer is connected to, such as a lower limit at home than at work. They are set in the same places as the schedules above.

Write one or more networks separated by `;`, each as `address=size`:

```
--throttle-upload-networks="14-00-7D-01-02-03=0; *=300KB"
```

* The address is the hardware (MAC) address of the gateway of the network, which is usually the router. This works for both Wi-Fi and cable. The name of a Wi-Fi network cannot be used.
* `*` is any network that is not listed, and also applies when the gateway is not known. Without it, such a network has no limit from this option.
* The size is the limit per second, written as for the schedules. The size `0` is no limit.

To find the address, set the option to `*=0` and run the backup on that network. The log then has a line with the address of the gateway, at the "Information" level:

```
The gateway of the network is 14-00-7D-01-02-03, and the upload limit is now unlimited
```

If the computer is connected to more than one of the listed networks, the lowest of their limits is used. The lowest of this limit, `--throttle-upload` (or `--throttle-download`) and the schedules applies, so a network with the size `0` is still limited by the others. The network is checked every 15 seconds while a backup or restore runs. A value that cannot be read stops the operation before it starts, with an error that names the option.

## Pausing the server at set times

From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, the server can be paused at set times with the server option `--pause-schedule`, written as the windows above but without sizes:

```
--pause-schedule="Mon-Fri 08:00-18:00;Sat,Sun 10:00-12:00"
```

When a window starts, the server pauses until the window ends, as a pause from the menu: no new task starts, and a task that is running is paused, but the uploads and downloads it has started are not. Resuming the server inside a window keeps it running until the next window starts, and a pause that lasts longer than the window is kept. The windows use the [time zone of the server](../../duplicati-programs/server.md#timezone), and are checked every 30 seconds.

The schedule is stored in the server settings, so it is kept when the server is started again without the option. Start the server with an empty value, `--pause-schedule=`, to remove it. There is no field for it in the user interface yet.

## Pausing the server on a metered connection

`--postpone-on-metered-connection` only holds back a backup that has not started. From canary 2.4.2.101 (2026-12-18), the server option `--pause-on-metered-connection` also pauses a backup that is running. When the connection becomes metered, the server pauses, and the uploads and downloads it has started are paused too. When the connection is no longer metered, the server resumes. The connection is checked every 30 seconds, and what counts as metered is described in [Metered connections](#metered-connections).

The whole server is paused, so backups to local folders wait too. Resuming the server while the connection is metered keeps it running until the connection becomes metered again. A server that was already paused is not resumed by this option. If the operating system does not tell whether the connection is metered, the server stays as it is.

The option is stored in the server settings, so it is kept when the server is started again without it. Start the server with `--pause-on-metered-connection=false` to turn it off.
