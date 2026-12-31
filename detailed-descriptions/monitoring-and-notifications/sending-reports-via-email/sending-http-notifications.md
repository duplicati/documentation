---
description: This page describes how to send reports via the HTTP protocol
---

# Sending HTTP notifications

The most versatile reporting option is the ability to send messages via the HTTP(s) protocol. By default messages are sent as a [form url encoded](https://en.wikipedia.org/wiki/Percent-encoding#The\_application.2Fx-www-form-urlencoded\_type) body in a request with the [POST](https://en.wikipedia.org/wiki/POST\_\(HTTP\)) verb.

To use the option, you only need to provide the url to send to:

<figure><img src="../../../.gitbook/assets/Screenshot 2024-11-20 at 14.50.14.png" alt=""><figcaption><p>Configuring a HTTP notification</p></figcaption></figure>

Besides the URL it is also possible to configure:

* The message body and type (JSON is supported)
* The HTTP verb used
* Conditions on when to send emails
* Conditions on what log elements to include

For details on how to customize the notification message, see the [section on customizing message content](custom-message-content.md).

### New in 2.0.9.106

You can now specify multiple urls, using the options:

```
--send-http-form-urls=
--send-http-json-urls=
```

These two options greatly simplify sending notifications to multiple destinations. Additionally, the options make it possible to send both the form-encoded result in text format as well as in JSON format.

### Heartbeat monitoring (missed backups)

A report is only sent when a backup runs. To be alerted when a scheduled backup stops running altogether, point the HTTP notification at a heartbeat monitor (dead man's switch) and send it only on success. The monitor raises an alert when the expected ping does not arrive in time, which covers failed backups and backups that never started.

For start and failure signals while a backup runs, see [Heartbeat monitoring](sending-live-status-reports.md#heartbeat-monitoring) in Sending live status reports. The setup below needs no keyword matching: the monitor only has to receive a request.

This works with any [Healthchecks.io](https://healthchecks.io)-compatible ping URL, for example from Healthchecks.io or [Heartbell](https://heartbell.dev/?ref=duplicati-docs):

```
--send-http-url=https://hc-ping.com/<uuid>
--send-http-level=Success,Warning
```

The ping URL accepts the default POST with the report as the body, so no message template is needed. Set the monitor's expected interval to match the backup schedule, plus some grace time for long backups. Treat the ping URL as a secret: anyone who has it can mark the backup as healthy.

### Authentication

If the server requires a username and password, put them in the URL, for example `https://user:password@example.com/report`. From canary 2.4.1.102 and stable 2.4.1.1, they are sent as HTTP Basic authentication, and are left out of the request URL and the logs. Earlier versions ignored them.

Use HTTPS when sending credentials, as Basic authentication does not encrypt them.

### Retries and certificates

If the request fails, it is retried `--send-http-retries` times (default `3`), waiting `--send-http-retry-delay` (default `1s`) between attempts.

For servers with a self-signed certificate, use `--send-http-accept-specified-ssl-hash=<sha1 hash>` to accept that specific certificate. `--send-http-accept-any-ssl-certificate` accepts any certificate and should only be used for testing, and `--send-http-ignore-revocation-failure` ignores failures to check whether the certificate is revoked.

To send the progress of running operations instead of a report when they finish, see [Sending live status reports](sending-live-status-reports.md).
