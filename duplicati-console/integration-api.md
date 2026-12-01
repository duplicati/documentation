---
description: >-
  This page describes the integration API of the Duplicati Console: how to
  create an API key, and how another system, such as an RMM, reads the status
  of machines and backups, the alert cases and the events with it.
---

# Integration API

The integration API lets another system read what the Duplicati Console knows about your organization: the organizations, the machines and how their backups stand, the open [alert cases](alert-cases.md) and the events behind them. It is made for systems that ask on a schedule, such as an RMM that shows the backup status on each device, or a script that keeps a ticket system up to date.

The API is read-only, with one exception: a key that is allowed to can [acknowledge an alert case](integration-api.md#acknowledge-an-alert).

{% hint style="info" %}
The integration API is an Enterprise feature, and a running Enterprise trial includes it. Every call checks the subscription, so a key stops working when the organization no longer has Enterprise, and works again when it does.
{% endhint %}

## API keys

Each system that calls the API gets its own key. Keys are created by an owner of the organization under **Settings → Integrations**.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-api-keys-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-api-keys-light.png" alt="The list of API keys on the Integrations page"></picture><figcaption></figcaption></figure>

### Creating a key

Select **Create API key**, and fill in:

- **Name** – The system that will use the key, so you can tell the keys apart later.
- **What the key can read** – What the key is allowed to do, see the table below. A new key starts out with the two that read.
- **Expires** – **Never**, **30 days**, **90 days** or **1 year**. A key that never expires works until you revoke it. An expiring key has to be replaced in the other system before it runs out.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-create-key-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-create-key-light.png" alt="The dialog for creating an API key" width="500"></picture><figcaption></figcaption></figure>

| In the console       | Scope                | Allows                                                                                          |
| -------------------- | -------------------- | ----------------------------------------------------------------------------------------------- |
| Machines and backups | `machines.read`      | Reading the organizations, their machines and the status of their backups                       |
| Alerts and cases     | `alerts.read`        | Reading the alert cases and the events                                                          |
| Acknowledge alerts   | `alerts.acknowledge` | Saying that an open alert case is known, which stops the messages about it being reported again |

When you select **Create key**, the key is shown. This is the only time it is shown, as the console only stores a hash of it. Copy it and store it in the system that will use it before selecting **Done**. The dialog also has a command that tests the key.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-key-created-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-key-created-light.png" alt="The dialog that shows the new API key once, with a command to test it" width="500"></picture><figcaption></figcaption></figure>

{% hint style="warning" %}
A key gives access to the names of your organizations, machines and backups and to their status, for the organization and every organization below it. Store it as you would a password, and give each system its own key, so one can be revoked without disturbing the others.
{% endhint %}

### The list of keys

| Column    | Description                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------ |
| Name      | The name the key was given.                                                                            |
| Key       | The first part of the key, which is enough to recognize it. The rest cannot be shown.                  |
| Can read  | What the key is allowed to do.                                                                         |
| Created   | When the key was created.                                                                              |
| Last used | When the key last called the API. This is recorded at most once per hour. Hover to see the exact time. |
| Expires   | When the key stops working, or **Never**.                                                              |
| Status    | **Active**, **Expired** or **Revoked**. Hover over **Revoked** to see when.                            |

Select **Revoke** on a key to stop it from working. This takes effect right away and cannot be undone; create a new key if the system needs access again. Keys that are revoked or expired are removed from the list after 30 days.

An organization can have 20 active keys.

## Calling the API

The API is at `https://api.duplicati.com/integrations/v1`. Send the key as a bearer token in the `Authorization` header of every request:

```bash
curl -H "Authorization: Bearer dci_..." https://api.duplicati.com/integrations/v1/identity
```

All the endpoints that read are `GET` requests with their parameters in the query string, so they can be called from the scripted or HTTP monitors that most RMMs have. Answers are JSON with camel-cased names. Times are in ISO 8601 with an offset, such as `2026-12-01T06:41:04+00:00`, and a time in a parameter is given the same way.

An OpenAPI description of the API is at `https://api.duplicati.com/integrations/v1/openapi.json`. It can be read without a key, and imported into tools that generate a client.

### Organizations a key can read

A key belongs to the organization it was created in, and reads that organization and every organization below it.

- Without parameters, an endpoint answers for the key's own organization only.
- With `includeSubOrganizations=true`, it also answers for the organizations below.
- With `organizationId`, it answers for that organization instead, which must be the key's own or one below it.

Every machine, alert and event names the organization it belongs to, so a managed service provider can read everything with one key and tell the customers apart.

### Paging

Lists are returned a page at a time. `limit` sets the size of a page, 50 when left out and at most 200. An answer with more pages has a `nextCursor`. Send it back as `cursor`, exactly as it was returned, to get the next page, and stop when `nextCursor` is `null`. A cursor only works with the endpoint that returned it.

### Errors

A request that fails is answered with an HTTP status and a message:

```json
{
  "error": {
    "message": "The API key does not have the required scope 'alerts.read'",
    "code": 403
  }
}
```

| Status | Meaning                                                                                                              |
| ------ | -------------------------------------------------------------------------------------------------------------------- |
| 400    | A parameter is not valid, such as a time that cannot be read, a `limit` outside 1 to 200, or a cursor from elsewhere |
| 401    | The key is missing, unknown, revoked or expired                                                                      |
| 402    | The organization does not have Enterprise                                                                            |
| 403    | The key is not allowed to do what the endpoint does                                                                  |
| 404    | The machine, alert or organization does not exist, or the key cannot read it                                         |
| 429    | Too many requests, see below                                                                                         |

### Limits

A key can make 120 requests per minute, and all the keys of an organization can together make 50,000 requests per day. A request over the limit is answered with status 429 and a `Retry-After` header with the number of seconds to wait.

Reading every machine once every few minutes stays far below these limits when the pages are large and only the changes are asked for, see [reading only what changed](integration-api.md#reading-only-what-changed).

## Endpoints

| Endpoint                             | Scope                | Returns                                             |
| ------------------------------------ | -------------------- | --------------------------------------------------- |
| `GET /identity`                      | None                 | The organization and scopes of the key              |
| `GET /organizations`                 | `machines.read`      | The key's organization and every organization below |
| `GET /machines`                      | `machines.read`      | The machines and the status of their backups        |
| `GET /machines/{machineId}`          | `machines.read`      | One machine, with its open alerts                   |
| `GET /alerts`                        | `alerts.read`        | The alert cases                                     |
| `POST /alerts/{alertId}/acknowledge` | `alerts.acknowledge` | Acknowledges an open alert case                     |
| `GET /events`                        | `alerts.read`        | The events, in the order they happened              |

### Identity

`GET /identity` tells which organization a key belongs to and what it is allowed to do. It needs no scope, so it is a quick way to check that a key works.

```json
{
  "organizationId": "org_4c1d...",
  "organizationName": "Acme Corp",
  "integrationApiKeyId": "dci_8c1f4a0e...",
  "scopes": ["machines.read", "alerts.read"]
}
```

### Organizations

`GET /organizations` lists the key's organization and every organization below it. Use it to map each organization to the customer or site it stands for in the other system.

| Parameter | Description                           |
| --------- | ------------------------------------- |
| `cursor`  | The `nextCursor` of the previous page |
| `limit`   | The size of a page                    |

```json
{
  "data": [
    { "id": "org_4c1d...", "name": "Acme Corp", "parentOrganizationId": null },
    {
      "id": "org_9e02...",
      "name": "Acme Copenhagen",
      "parentOrganizationId": "org_4c1d..."
    }
  ],
  "nextCursor": null
}
```

### Machines

`GET /machines` lists the machines with the status of each of their backups.

| Parameter                 | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `organizationId`          | Read this organization instead of the key's own               |
| `includeSubOrganizations` | `true` to also return the machines of the organizations below |
| `updatedSince`            | Only the machines that changed after this time                |
| `cursor`                  | The `nextCursor` of the previous page                         |
| `limit`                   | The size of a page                                            |

```json
{
  "data": [
    {
      "id": "FS-01-3f6a...",
      "organizationId": "org_9e02...",
      "organizationName": "Acme Copenhagen",
      "name": "FS-01",
      "operatingSystem": "Windows",
      "hostnameSuffix": "cph.acme.example",
      "clientVersion": "2.4.1.1",
      "tags": ["Servers"],
      "online": true,
      "lastOnlineAt": "2026-12-01T06:40:12+00:00",
      "licensed": true,
      "lastSuccessfulBackupAt": "2026-11-28T02:14:51+00:00",
      "backups": [
        {
          "id": "3",
          "name": "Finance",
          "lastStatus": "Failed",
          "lastReportAt": "2026-12-01T02:13:40+00:00",
          "expectedNextAt": "2026-12-02T02:00:00+00:00",
          "sourceBytes": 48211734528,
          "destinationBytes": 31094702080,
          "summary": "The backup failed because the destination could not be reached.",
          "restoreTest": {
            "lastTestAt": "2026-11-20T03:00:09+00:00",
            "lastTestStatus": "Success",
            "lastPassedAt": "2026-11-20T03:00:09+00:00",
            "dueAt": "2026-12-20T03:00:09+00:00",
            "overdue": false
          }
        }
      ],
      "openAlertCount": 1,
      "updatedAt": "2026-12-01T02:13:44+00:00",
      "consoleUrl": "https://app.duplicati.com/app/machines/FS-01-3f6a..."
    }
  ],
  "nextCursor": null,
  "asOf": "2026-12-01T06:40:34+00:00"
}
```

| Field                    | Description                                                                                                                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                     | The id the machine reports with. It is unique within its organization, and the events and alerts name the machine by it.                                                                  |
| `name`                   | The name of the machine.                                                                                                                                                                  |
| `hostnameSuffix`         | The last part of the machine's host name, which helps to match it to a device in the other system.                                                                                        |
| `tags`                   | The names of the tags on the machine.                                                                                                                                                     |
| `online`, `lastOnlineAt` | Whether the machine is connected to the console right now, and when it last was.                                                                                                          |
| `licensed`               | Whether the machine has a license. Without one, nothing but its name is tracked.                                                                                                          |
| `lastSuccessfulBackupAt` | When any backup on the machine last succeeded.                                                                                                                                            |
| `backups`                | One entry for each backup that has reported, as its last report left it.                                                                                                                  |
| `lastStatus`             | `Success`, `Warning`, `Failed` or `Unknown`, where `Unknown` means that nothing has reported yet.                                                                                         |
| `expectedNextAt`         | When the machine expects to run the backup next, when it has said so.                                                                                                                     |
| `summary`                | A short description of the last run in words, when one was written.                                                                                                                       |
| `restoreTest`            | How the backup stands with its [restore tests](restore-test-policies.md): the last test, the last test that passed, when the next one is due under the policy, and whether it is overdue. |
| `openAlertCount`         | The number of alert cases that are open for the machine.                                                                                                                                  |
| `updatedAt`              | When anything in the entry last changed.                                                                                                                                                  |
| `consoleUrl`             | A link to the machine in the console.                                                                                                                                                     |

#### Reading only what changed

To keep another system up to date, read all the machines once and afterwards only the ones that changed:

1. Call `/machines` without `updatedSince`, and follow `nextCursor` until all pages are read. Keep the `asOf` of the first page.
2. The next time, send that `asOf` as `updatedSince`. Keep the `asOf` of the first page of this answer for the time after.

`asOf` is set slightly before the time of the call, so a change that was being saved during the call is returned the next time. A machine can therefore be returned twice, which is harmless when the answer replaces what was stored.

### One machine

`GET /machines/{machineId}` returns one machine in the same shape as the list, together with the alert cases that are open for it. The machine is looked for in the key's organization and the organizations below it.

```json
{
  "machine": { "id": "FS-01-3f6a...", "name": "FS-01" },
  "openAlerts": [
    { "id": "alc_5b2f...", "kind": "BackupFailed", "state": "Open" }
  ]
}
```

The example leaves out most fields. The machine has the fields of the machine list, and each alert the fields of the alert list.

Escape the id as a part of a path. In particular, write a `/` in an id as `%2F`. If two organizations have a machine with the same id, the answer is status 400, and the organization has to be named with `organizationId`.

### Alerts

`GET /alerts` lists the [alert cases](alert-cases.md). An organization that has not turned on alert cases gets an empty list.

| Parameter                 | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| `organizationId`          | Read this organization instead of the key's own                    |
| `includeSubOrganizations` | `true` to also return the cases of the organizations below         |
| `state`                   | `open` (when left out), `resolved` or `all`                        |
| `machineId`               | Only the cases of this machine                                     |
| `openedSince`             | Only the cases whose current incident opened at or after this time |
| `cursor`                  | The `nextCursor` of the previous page                              |
| `limit`                   | The size of a page                                                 |

```json
{
  "data": [
    {
      "id": "alc_5b2f8d0c41e79a36b0c2d1f4a8e73c95",
      "organizationId": "org_9e02...",
      "organizationName": "Acme Copenhagen",
      "machineId": "FS-01-3f6a...",
      "machineName": "FS-01",
      "backupId": "3",
      "backupName": "Finance",
      "kind": "BackupFailed",
      "state": "Open",
      "incident": 1,
      "openedAt": "2026-11-29T02:13:40+00:00",
      "occurrences": 3,
      "lastOccurrenceAt": "2026-12-01T02:13:40+00:00",
      "resolvedAt": null,
      "resolvedBy": null,
      "consoleUrl": "https://app.duplicati.com/app/alert-center/cases",
      "acknowledgedAt": null,
      "acknowledgedBy": null,
      "acknowledgedReference": null
    }
  ],
  "nextCursor": null
}
```

| Field                      | Description                                                                                                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                       | The id of the case. It stays the same when the problem comes back, with a higher `incident`.                                                                                       |
| `kind`                     | `BackupFailed`, `BackupWarning`, `MissedBackup`, `Abnormality`, `RestoreTestFailed` or `RestoreTestOverdue`.                                                                       |
| `state`                    | `Open` or `Resolved`.                                                                                                                                                              |
| `incident`                 | How many times this problem has opened for this backup, starting at 1. The `id` and the `incident` together name one occurrence of the problem, which is what a ticket stands for. |
| `openedAt`                 | When the current incident opened.                                                                                                                                                  |
| `occurrences`              | How many times the problem was reported in the current incident, the first report included.                                                                                        |
| `resolvedAt`, `resolvedBy` | When and how the case was resolved: `SuccessReport`, `RestoreTestPassed`, `Superseded` (a later report of another kind replaced it), `Manual` or `Expired`.                        |
| `acknowledgedAt`           | When the current incident was acknowledged, or `null`.                                                                                                                             |
| `acknowledgedBy`           | `Integration` when another system acknowledged it through this API, `Ticket` when its ticket was closed in the PSA.                                                                |
| `acknowledgedReference`    | What the system that acknowledged it knows the case by, such as a ticket number.                                                                                                   |

### Acknowledge an alert

`POST /alerts/{alertId}/acknowledge` says that an open alert case is known and being dealt with. From then on, no message is sent when the problem is reported again, neither to the notification channels nor in the events of this API. The case stays open, as only a report from the backup can tell that it is well again, and the message that the case is resolved is still sent. See [acknowledged cases](alert-cases.md#acknowledged-cases).

The request can be sent without a body, or with a JSON body that tells who acknowledged it:

```bash
curl -X POST \
  -H "Authorization: Bearer dci_..." \
  -H "Content-Type: application/json" \
  -d '{ "reference": "INC-1042", "note": "Disk is being replaced" }' \
  https://api.duplicati.com/integrations/v1/alerts/alc_5b2f8d0c41e79a36b0c2d1f4a8e73c95/acknowledge
```

| Field       | Description                                                                            |
| ----------- | -------------------------------------------------------------------------------------- |
| `reference` | What your system knows the case by, such as its ticket number. At most 200 characters. |
| `note`      | Why, in your own words. At most 500 characters.                                        |

The answer is the alert, in the shape of the alert list. The call is safe to repeat: a case that is already acknowledged, or that is no longer open, is returned as it is and nothing changes. A system that acknowledges when it closes its own ticket therefore does not have to check first whether the case resolved itself.

An acknowledgement belongs to the incident. If the case is resolved and the problem comes back, the new incident starts out unacknowledged.

### Events

`GET /events` returns the events of the organization in the order they happened: the backup reports, the restore tests, the alert cases that open, repeat and resolve, and the other events that can be sent to a notification channel. Each event has the same shape as the body of a [webhook](webhook-payload.md), so this endpoint is the polling twin of a webhook, for a system that cannot receive requests.

| Parameter                 | Description                                                                   |
| ------------------------- | ----------------------------------------------------------------------------- |
| `organizationId`          | Read this organization instead of the key's own                               |
| `includeSubOrganizations` | `true` to also return the events of the organizations below                   |
| `since`                   | Where to start when there is no cursor yet: only the events from this time on |
| `cursor`                  | The `nextCursor` of the previous call                                         |
| `limit`                   | The size of a page                                                            |

```json
{
  "data": [
    {
      "schemaVersion": 1,
      "id": "not_0d5c1f1e-6a57-4f0b-9c0e-3b1c8a2f7d44",
      "eventKey": "alert.opened",
      "severity": "Warning",
      "occurredAt": "2026-11-29T02:13:44+00:00",
      "organization": {
        "id": "org_9e02...",
        "name": "Acme Copenhagen",
        "rootOrganizationId": "org_4c1d..."
      },
      "machine": { "id": "FS-01-3f6a...", "name": "FS-01" },
      "backup": { "id": "3", "name": "Finance" },
      "summary": "Backup failed: Finance on FS-01: An alert was opened for backup Finance on FS-01.",
      "consoleUrl": "https://app.duplicati.com/app/alert-center/alerts/not_0d5c1f1e-6a57-4f0b-9c0e-3b1c8a2f7d44",
      "data": {
        "alertCaseId": "alc_5b2f8d0c41e79a36b0c2d1f4a8e73c95",
        "incident": 1,
        "kind": "BackupFailed"
      }
    }
  ],
  "nextCursor": "ZXZlbnRz...",
  "hasMore": false
}
```

The fields of an event are described under [webhook payload](webhook-payload.md#the-fields).

This list is read differently from the others, as it never ends:

1. The first call has no cursor. Send `since` to start at a time of your choice. Without it, the list starts at the oldest event the console still has.
2. Keep the `nextCursor` of every answer, and send it as `cursor` in the next call. It is returned on the last page too.
3. While `hasMore` is `true`, call again right away. When it is `false`, wait until the next scheduled run.

An event is returned once it is 30 seconds old. Until then the list of events is still settling, and returning them earlier could let a cursor pass an event that had not appeared yet.

## Examples

### Backup status on a device in an RMM

Most RMMs can run a script or call an HTTP address on a schedule and keep the result in a custom field on the device.

- **One call for everything.** Read `/machines?includeSubOrganizations=true&limit=200` from one central place every few minutes, with `updatedSince` after the first run, and write the result to the devices. Match a machine to a device by `name`, helped by `hostnameSuffix` and `organizationName` when names repeat across customers.
- **One call per device.** Let each device ask for its own status with `/machines/{machineId}`. This is simpler to set up, but uses one request per device per run, so keep the interval long enough for the number of devices to stay within the [limits](integration-api.md#limits).

Useful values for the device are the worst `lastStatus` among its `backups`, `lastSuccessfulBackupAt`, `openAlertCount`, whether any backup has `restoreTest.overdue`, and `consoleUrl` as a link back to the console.

### Tickets in a system without a built-in integration

For ConnectWise PSA, Autotask PSA and HaloPSA the console can create the tickets itself, see [PSA ticketing](psa-ticketing.md). For another system:

1. Poll `/events` and act on three event keys: create a ticket on `alert.opened`, add a comment on `alert.repeated` and close the ticket on `alert.resolved`. A [webhook](webhook-payload.md) that subscribes to the same three events does the same without polling.
2. Use the `alertCaseId` and `incident` in the `data` of the event as the key of the ticket. They are the same on every event of one occurrence of the problem.
3. When someone closes the ticket by hand while the case is still open, call [acknowledge](integration-api.md#acknowledge-an-alert) with the ticket number as `reference`, so the console stops sending `alert.repeated` for it.

If you need another PSA/RMM system supported, please contact Duplicati Support.
