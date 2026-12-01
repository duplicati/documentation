---
description: >-
  This page describes the structured JSON that a webhook channel of the
  Duplicati Console sends, the fields of each event, and how the receiver
  verifies and handles the requests.
---

# Webhook payload

A webhook channel calls an address of your choice each time one of its subscribed events happens. With the structured JSON format, the request has the same fields for every event, so a ticket system, an incident management tool or your own code can act on it without reading a text.

A webhook is added like the other notification channels, under **Alert Center → Settings → Channels**. This page describes what the receiver gets. For the settings of a channel, its delivery log and the signing secret, see [notification channels](using-the-duplicati-console.md#notification-channels).

## Choosing the format

The **Payload format** of a webhook is one of:

* **Structured JSON (recommended)** – The format this page describes. It is the choice for a new webhook.
* **Plain text (legacy)** – A message in text, as webhooks were sent before the structured format existed. Webhooks from that time keep this format until you change it.

To move a webhook to the structured format, edit it and choose **Structured JSON (recommended)**. The receiver has to be changed at the same time, as the two formats have nothing in common.

## The request

The console sends the event as the JSON body of a request to the address of the webhook, with the method the webhook is set to and the content type `application/json`. A request for the event **Alert Opened** looks like this:

```json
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
    "eventKey": "alert.opened",
    "organizationId": "org_9e02...",
    "alertCaseId": "alc_5b2f8d0c41e79a36b0c2d1f4a8e73c95",
    "incident": 1,
    "kind": "BackupFailed",
    "machineId": "FS-01-3f6a...",
    "machineName": "FS-01",
    "backupId": "3",
    "backupName": "Finance",
    "openedAt": "2026-11-29T02:13:40+00:00",
    "occurrences": 1,
    "sourceEventKey": "backupreport.received.failed",
    "sourceId": "...",
    "occurredAt": "2026-11-29T02:13:40+00:00"
  }
}
```

### The fields

| Field           | Description                                                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `schemaVersion` | The version of this format, currently `1`. Within a version, fields are only ever added, so a receiver should ignore fields it does not know.                            |
| `id`            | The id of the notification. It is the same in the Alert Center, in the [events of the integration API](integration-api.md#events) and on every retry.                    |
| `eventKey`      | The event, such as `alert.opened`. See the list below.                                                                                                                   |
| `severity`      | `Info`, `Notice`, `Warning` or `Critical`, as the Alert Center shows the event.                                                                                          |
| `occurredAt`    | When the console handled the event.                                                                                                                                      |
| `organization`  | The organization the event happened in, with its id and name. For an event of a sub-organization this is the sub-organization, and `rootOrganizationId` is the organization at the top of its tree. |
| `machine`       | The id and name of the machine the event is about, or `null` for an event that is not about a machine.                                                                   |
| `backup`        | The id and name of the backup the event is about, or `null`.                                                                                                             |
| `summary`       | One line that describes the event in words, for showing to a person.                                                                                                     |
| `consoleUrl`    | A link to the notification in the Alert Center.                                                                                                                          |
| `data`          | The details of the event. What it holds depends on the event.                                                                                                            |

Use `eventKey`, `severity`, `organization`, `machine` and `backup` to route and file an event, and `summary` and `consoleUrl` to show it. These are the same for every event. Reach into `data` only for what the other fields do not give.

### The events

A webhook gets the events it subscribes to. These are the ones about backups:

| Event key                           | Severity   | Sent when                                                              |
| ----------------------------------- | ---------- | ---------------------------------------------------------------------- |
| `backupreport.received.success`     | `Info`     | A backup reported success                                              |
| `backupreport.received.warning`     | `Warning`  | A backup reported warnings                                             |
| `backupreport.received.failed`      | `Critical` | A backup reported a failure                                            |
| `backupreport.abnormality.detected` | `Warning`  | A [monitoring profile](backup-monitoring.md) found a backup that deviates |
| `restoretest.received.success`      | `Info`     | A restore test passed                                                  |
| `restoretest.received.warning`      | `Warning`  | A restore test completed with warnings                                 |
| `restoretest.received.failed`       | `Critical` | A restore test failed                                                  |
| `restoretest.overdue`               | `Warning`  | A backup is overdue under its [restore test policy](restore-test-policies.md) |
| `alert.opened`                      | `Warning`  | A problem was found while no [alert case](alert-cases.md) for it was open |
| `alert.repeated`                    | `Warning`  | The problem of an open alert case was reported again                   |
| `alert.resolved`                    | `Info`     | An open alert case was closed                                          |

{% hint style="info" %}
To keep one ticket or incident per problem, subscribe the webhook to the three `alert` events and not to the events of the individual reports. A channel that subscribes to both gets two requests for the same failed backup.
{% endhint %}

### The data of the alert events

The three alert events carry the same `data`:

| Field            | Description                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `alertCaseId`    | The id of the alert case. It names the backup and the kind of problem, and stays the same when the problem comes back.                   |
| `incident`       | How many times this problem has opened for this backup, starting at 1.                                                                   |
| `kind`           | `BackupFailed`, `BackupWarning`, `MissedBackup`, `Abnormality`, `RestoreTestFailed` or `RestoreTestOverdue`.                             |
| `openedAt`       | When this incident opened.                                                                                                               |
| `occurrences`    | How many times the problem has been reported in this incident, the first report included.                                                |
| `sourceEventKey` | The event that caused this one, such as `backupreport.received.failed`, or `null` when the case expired.                                 |
| `sourceId`       | The id of what the causing event was about: a backup report, an abnormality or a restore test report.                                    |
| `resolvedBy`     | Only on `alert.resolved`: `SuccessReport`, `RestoreTestPassed`, `Superseded`, `Manual` or `Expired`. See [how a case is resolved](alert-cases.md#how-a-case-is-resolved). |

`alertCaseId` and `incident` together name one occurrence of a problem. Use the two as the key of a ticket: create it on `alert.opened`, find it again on `alert.repeated` and `alert.resolved`.

An [acknowledged](alert-cases.md#acknowledged-cases) case sends no `alert.repeated` until it is resolved.

## Verifying a request

A webhook with a signing secret signs its requests, so the receiver can tell that a request comes from the Duplicati Console and was not changed on the way. The secret is shown once when the webhook is created, see [webhook signing secrets](using-the-duplicati-console.md#webhook-signing-secrets).

| Header                  | Content                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| `X-Duplicati-Signature` | `t=<timestamp>,v1=<signature>`, where the timestamp is in Unix seconds                       |
| `X-Duplicati-Event`     | The event key, such as `alert.opened`                                                       |
| `X-Duplicati-Delivery`  | An id that is unique to the delivery and the same on every retry                            |

The signature is the lowercase hex HMAC-SHA256 of the timestamp, a period and the request body, with the signing secret as the key. To verify a request:

1. Read the timestamp and the signature from the `X-Duplicati-Signature` header.
2. Compute the HMAC-SHA256 of `<timestamp>.<body>` with the signing secret. Use the body exactly as it was received, before it is parsed.
3. Compare the result with the signature, in a way that takes the same time whatever the difference is.
4. Reject the request when the timestamp is more than a few minutes from the current time, so a captured request cannot be sent again later.

{% tabs %}
{% tab title="Python" %}
```python
import hashlib
import hmac
import time


def is_from_duplicati(secret: str, header: str, body: bytes, tolerance: int = 300) -> bool:
    parts = dict(part.split("=", 1) for part in header.split(","))
    timestamp, signature = parts.get("t", ""), parts.get("v1", "")
    if not timestamp.isdigit() or abs(time.time() - int(timestamp)) > tolerance:
        return False

    expected = hmac.new(secret.encode(), timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```
{% endtab %}

{% tab title="Node.js" %}
```javascript
const crypto = require('node:crypto');

function isFromDuplicati(secret, header, body, tolerance = 300) {
  const parts = Object.fromEntries(header.split(',').map((part) => part.split('=', 2)));
  const timestamp = parts.t ?? '';
  const signature = Buffer.from(parts.v1 ?? '', 'hex');
  if (!/^\d+$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > tolerance) return false;

  const expected = crypto.createHmac('sha256', secret).update(`${timestamp}.`).update(body).digest();
  return expected.length === signature.length && crypto.timingSafeEqual(expected, signature);
}
```
{% endtab %}
{% endtabs %}

In both examples `header` is the value of the `X-Duplicati-Signature` header, and `body` is the raw body of the request as bytes.

## Answering a request

Answer with a status in the 200 range when the event is received. Any other answer, and no answer at all, counts as a failed delivery.

* **Retries.** A failed delivery is tried again for up to two days. The [delivery log](using-the-duplicati-console.md#delivery-status-and-delivery-log) of the channel shows each delivery and its last error.
* **Duplicates.** A request can arrive more than once, for example when the receiver handled it but answered too late. The `X-Duplicati-Delivery` header is the same on every retry of a delivery, so keep the ids you have handled for a while and skip a request whose id you have seen.
* **Order.** Requests are sent as the events happen, but a retry can arrive after a later event. For alert events, `incident` and `occurrences` tell which is the newest.
* **A failing receiver.** When 10 deliveries to a webhook fail in a row, the console stops sending new events to it and emails the owners of the organization. Delivery resumes when a retry succeeds, or when the webhook is tested or saved.

A system that cannot receive requests, or that was down for longer than two days, can read the same events from the [events of the integration API](integration-api.md#events).

## Testing a webhook

**Test channel** in the list of channels sends a test request in the same format, signed like any other. It has the event key `notification.destination.test`, no machine, no backup and an empty `data`:

```json
{
  "schemaVersion": 1,
  "id": "not_test_6f0f6f0e-1c37-4f55-a3c1-8f0a36a0c2de",
  "eventKey": "notification.destination.test",
  "severity": "Info",
  "occurredAt": "2026-12-01T06:41:04+00:00",
  "organization": { "id": "org_4c1d...", "name": "Acme Corp", "rootOrganizationId": "org_4c1d..." },
  "machine": null,
  "backup": null,
  "summary": "This is a test webhook message from the Duplicati Console",
  "consoleUrl": "https://app.duplicati.com/app/alert-center",
  "data": {}
}
```

## Sub-organizations and filters

A webhook that is set to also send the events of sub-organizations gets the events of every organization below the one it was added in. The `organization` of each request tells which one, which is what a managed service provider needs to file the event under the right customer.

The filters of a channel limit it to certain machines, backups or tags. An event that does not match is not sent.
