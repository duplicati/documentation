---
description: >-
  This page describes how to connect the Duplicati Console to ConnectWise PSA,
  Autotask PSA or HaloPSA, so each problem with a backup becomes one ticket
  that is updated and closed as the problem develops.
---

# PSA ticketing

With a PSA connection, the Duplicati Console keeps the tickets about your backups for you. Each [alert case](alert-cases.md), which is one problem with one backup, becomes one ticket:

* When a problem is found, a ticket is created for the right company.
* When the problem is reported again, a note is added to the ticket.
* When the backup is well again, the ticket is closed with a note that tells why.

A backup that fails every night for a week is then one ticket with six notes, not seven tickets.

The console works with **ConnectWise PSA**, **Autotask PSA** and **HaloPSA**. For another ticket system, see the [integration API](integration-api.md#tickets-in-a-system-without-a-built-in-integration) and [webhooks](webhook-payload.md).

{% hint style="info" %}
PSA ticketing is an Enterprise feature, and a running Enterprise trial includes it. Only an owner of the organization can see and manage the connections.
{% endhint %}

## Setting it up

There are four steps, which the sections below describe:

1. Turn on [alert cases](alert-cases.md#turning-cases-on), if they are not on already. A ticket is only created from a case.
2. [Add a connection](psa-ticketing.md#adding-a-connection) to the PSA, and choose what a ticket is given.
3. [Map your organizations](psa-ticketing.md#mapping-organizations-to-companies) to the companies in the PSA.
4. [Add a ticket channel](psa-ticketing.md#adding-a-ticket-channel) that points at the connection. No ticket is created before this is done.

Connections are found under **Settings → Integrations**, in the section **Ticketing systems**.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-psa-connections-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-psa-connections-light.png" alt="The list of PSA connections, one working and in use and one disabled with a failed test"></picture><figcaption></figcaption></figure>

## Adding a connection

Select **Add connection**, choose the ticketing system, and give the connection a name and the credentials of an API user in the PSA.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-psa-add-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-psa-add-light.png" alt="The dialog for adding a ConnectWise PSA connection" width="500"></picture><figcaption></figcaption></figure>

What is asked for depends on the ticketing system:

{% tabs %}
{% tab title="ConnectWise PSA" %}
| Field       | What to enter                                                               |
| ----------- | --------------------------------------------------------------------------- |
| Address     | The address you open ConnectWise at, such as `https://na.myconnectwise.net` |
| Company ID  | The company name you sign in to ConnectWise with                            |
| Public key  | The public key of an API member in ConnectWise                              |
| Private key | The private key of the same API member                                      |

The API member needs to be allowed to read companies and service boards, and to create and update service tickets and their notes.
{% endtab %}

{% tab title="Autotask PSA" %}
| Field         | What to enter                            |
| ------------- | ---------------------------------------- |
| API user name | The user name of an API user in Autotask |
| Secret        | The secret of the same API user          |

No address is asked for, as the console finds the Autotask zone of the API user itself.

When you create the API user in Autotask, choose **Integration Vendor** under **API Tracking Identifier** and pick Duplicati from the list. No tracking identifier is entered in the console.

The API user needs to be allowed to read companies, and to create and update tickets and their notes. In Autotask, the place a ticket is created in is a **queue**, and the console calls it that.
{% endtab %}

{% tab title="HaloPSA" %}
| Field         | What to enter                                                                      |
| ------------- | ---------------------------------------------------------------------------------- |
| Address       | The address you open HaloPSA at, such as `https://example.halopsa.com`             |
| Client ID     | The client id of an API application in HaloPSA that signs in with client credentials |
| Client secret | The secret of the same application                                                 |
| Tenant        | Optional. Only for a hosted HaloPSA that asks for it                               |

The application needs the permissions `read:tickets`, `edit:tickets` and `read:customers`, and the agent it signs in as must be allowed the same. The console asks for these three and nothing more, so `all` and `admin` are not needed. In HaloPSA, the place a ticket is created in is a **team**, and the console calls it that.
{% endtab %}
{% endtabs %}

Select **Save and test**. The console saves the connection, checks that it can sign in to the ticketing system, and then shows the rest of the settings. No ticket is created by the test.

The credentials are stored encrypted and cannot be shown again. To change them, open the connection and select **Replace credentials**; the new ones replace the stored ones as a whole. When the address of a connection is changed, the credentials have to be entered again, so they are never sent to an address they were not meant for.

An organization can have 10 connections.

## What a ticket is given

Open a connection with the edit button to choose what its tickets are given. The lists are read from the ticketing system. If they cannot be read, the ids can be typed in instead.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-psa-settings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-psa-settings-light.png" alt="The settings of a ConnectWise PSA connection" width="500"></picture><figcaption></figcaption></figure>

### New tickets

| Setting                   | Description                                                                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Board, Queue or Team      | Where the tickets are created.                                                                                                                      |
| Status of a new ticket    | The status a ticket is created with, and reopened to.                                                                                               |
| Status of a closed ticket | The status a ticket is closed to.                                                                                                                   |
| Type                      | The type of the tickets.                                                                                                                            |
| Source                    | The source of the tickets. HaloPSA has no list of sources, so there the setting is not used.                                                        |
| Default company           | The company for an organization that is not mapped to one. Without it, such an organization gets no ticket.                                         |

A setting that is left empty is left to the ticketing system, which then uses its own default. In ConnectWise PSA the statuses and types belong to the board, so they are read again, and what was chosen is cleared, when another board is chosen.

### Priority

| Setting                    | Used for                                                                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Priority of a failure      | A failed backup and a failed restore test                                                                   |
| Priority of other problems | A backup with warnings, a missed backup, a backup abnormality and an overdue restore test                   |

### Following the alert

| Setting                                                          | Description                                                                                                                                                             |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Add a note to the ticket each time the problem is reported again | Without it, the ticket is created and closed, and nothing is written in between.                                                                                        |
| Close the ticket when the alert is resolved                      | Without it, the ticket stays open for someone to close, and a problem that returns is noted on it.                                                                      |
| Reopen within (hours)                                            | A problem that returns this soon after its ticket was closed reopens the ticket with a note. Later, or with 0, it gets a new ticket. At most 2160 hours, which is 90 days. |
| Note when closing                                                | The note a ticket is closed with. Leave it empty for the standard note.                                                                                                 |

In your own closing note, these are filled in:

| Placeholder       | Filled in with                                                         |
| ----------------- | ---------------------------------------------------------------------- |
| `{{reason}}`      | What closed the case, such as "A successful backup report closed the alert." |
| `{{machine}}`     | The name of the machine                                                |
| `{{backup}}`      | The name of the backup                                                 |
| `{{occurrences}}` | How many times the problem was reported                                |

### Testing a connection

**Test connection** in the dialog, or **Test** in the list, checks that the console can sign in to the ticketing system with the address and credentials of the connection. The list shows the outcome in the **Connection** column:

* **Works** – The last test succeeded. Hover to see when.
* **Failed** – The last test failed. Hover to see what the ticketing system answered.
* **Not tested** – The address and credentials have not been tested since they were entered.

## Mapping organizations to companies

A ticket belongs to a company in the PSA. Select **Companies** on a connection to choose the company for the organization itself and for each organization below it.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-psa-companies-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-psa-companies-light.png" alt="Mapping organizations to the companies of the PSA, after matching two of them by name" width="600"></picture><figcaption></figcaption></figure>

* **Match by name** fills in the company for each organization that has none, when exactly one company has the same name, or the same identifier, as the organization. Nothing is saved until you select **Save**, so check the matches first.
* **Only without a company** shows the organizations that still need one.
* **Search organizations** finds an organization when there are many. The dialog shows 50 organizations at a time.

An organization without a company uses the **Default company** of the connection. If the connection has none, the organization gets no ticket, and the list of connections shows an information icon next to the number of mapped organizations as a reminder. A ticket that could not be created for this reason is listed as **Gave up** in the [delivery log](using-the-duplicati-console.md#delivery-status-and-delivery-log) of the ticket channel; hover over the warning icon to see which organization is not mapped. It does not count as a failed delivery, so one customer that is not mapped does not stop the tickets of the others.

{% hint style="info" %}
When an organization is mapped after its problem was first reported, its ticket is created the next time the problem is reported.
{% endhint %}

## Adding a ticket channel

A connection tells how to reach the PSA. A **ticket channel** tells which alerts become tickets, and is added like the other notification channels: go to **Alert Center → Settings → Channels**, select **Add channel** and then **Add PSA tickets**.

<figure><picture><source srcset="../.gitbook/assets/console-channels-ticket-dialog-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-channels-ticket-dialog-light.png" alt="The dialog for a PSA ticket channel" width="450"></picture><figcaption></figcaption></figure>

| Setting           | Description                                                                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name              | The name of the channel in the list.                                                                                                                                                        |
| PSA connection    | The connection the tickets are created through.                                                                                                                                             |
| Subscribed events | The three alert events, see below. All three are selected for a new channel.                                                                                                                |
| Sub-organizations | Check this to also create tickets for the alerts of the organizations below. A managed service provider with one sub-organization per customer needs this.                                  |
| Filters           | Limits the channel to certain machines, backups or tags. With two connections, or two boards, filters decide which alerts go where.                                                         |

| Event          | What the channel does                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Alert Opened   | Creates a ticket. If the earlier ticket of the same problem was closed within the reopen window, that ticket is reopened instead. |
| Alert Repeated | Adds a note to the ticket, when the connection is set to do so.                                                                 |
| Alert Resolved | Closes the ticket with the closing note, when the connection is set to do so.                                                   |

A ticket channel only offers the alert events. The events of the individual reports, such as a failed backup, would create one ticket per report.

In the list of channels, a ticket channel is shown with a ticket icon. It has no **Test channel** button, as a test message would create a ticket; test the connection instead. The **Delivery** column and the [delivery log](using-the-duplicati-console.md#delivery-status-and-delivery-log) work as for the other channels, and tell when the ticketing system could not be reached.

<figure><picture><source srcset="../.gitbook/assets/console-channels-ticket-list-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-channels-ticket-list-light.png" alt="The list of channels with a ticket channel next to an email and a webhook channel"></picture><figcaption></figcaption></figure>

A connection that a channel uses cannot be deleted. The **Used by** column of the list of connections tells how many channels use each connection; hover to see their names.

## What a ticket looks like

The summary of a ticket names the problem, the backup and the machine, such as **Backup failed: Finance on FS-01**. The description has the details and links back to the console:

```
Backup failed: Finance on FS-01

Organization: Acme Copenhagen
Machine: FS-01
Backup: Finance
Open since: 2026-11-29 02:13 UTC

Machine in the Duplicati Console: https://app.duplicati.com/app/machines/...
Alert cases: https://app.duplicati.com/app/alert-center/cases
Alert case id: alc_5b2f8d0c41e79a36b0c2d1f4a8e73c95
```

A note for a problem that was reported again tells when, and how many times it has been reported since the case opened. The standard closing note tells what closed the case, since when it was open and how many times the problem was reported.

Where a note is written depends on the ticketing system:

| Ticketing system | A note is added as                                                                 |
| ---------------- | ---------------------------------------------------------------------------------- |
| ConnectWise PSA  | A discussion note on the ticket, and a resolution note when the ticket is closed   |
| Autotask PSA     | A ticket note of the default note type of your account, published to all Autotask users |
| HaloPSA          | A private note that is hidden from the end user and sends no email                 |

### When a problem comes back

When a problem returns after its case was resolved, the case opens again as a new [incident](alert-cases.md#incidents). If the ticket of the earlier incident was closed within the **Reopen within** hours of the connection, that ticket is reopened and noted. Otherwise a new ticket is created, and its description tells which incident it is.

If someone has opened that ticket again in the ticketing system in the meantime, the returning problem is added to it as a note, and the ticket follows the case again.

### When the ticketing system cannot be reached

A ticket that cannot be created or updated is tried again, for up to two days, like any other notification. Before a ticket is created, the console asks the ticketing system whether the ticket already exists, so a retry never creates a second ticket for the same incident.

While a ticket waits to be tried again, the case can move on: the backup is well again, or a resolved problem has returned. What waited is then no longer written to the ticket, as that would open a ticket for a problem that is gone, or close the ticket of a problem that is back. It is listed as **Gave up** in the delivery log with the reason, and does not count as a failed delivery.

When the deliveries of a channel keep failing, the console stops sending to it and emails the owners, as described under [delivery status](using-the-duplicati-console.md#delivery-status-and-delivery-log). Test the connection, and then edit and save the channel to resume.

No tickets are created or updated while a connection is disabled.

## Tickets closed in the ticketing system

Sometimes a technician closes a ticket by hand while the backup still has the problem, for example because a repair is planned. Without more, the console would keep adding notes to the closed ticket.

With a **callback address**, the ticketing system tells the console when a ticket changes. When a ticket of an open case turns out to be closed, the case is [acknowledged](alert-cases.md#acknowledged-cases):

* The case stays open, as only a report from the backup can tell that it is well again.
* No more messages are sent while the problem is reported again, and nothing more is written to the ticket.
* When the backup is well again, the case is resolved as usual. If the problem comes back later, it gets a new ticket, or reopens the old one within the reopen window.

To set it up, open the connection and select **Create address** under **Tickets closed in the ticketing system**.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-psa-callback-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-psa-callback-light.png" alt="The callback address of a connection, shown once after it was created" width="600"></picture><figcaption></figcaption></figure>

Copy the address, and enter it in the ticketing system as the address to call when a ticket changes: a callback in ConnectWise PSA, a ticket webhook in Autotask PSA, a webhook in HaloPSA. The console does not register the address in the ticketing system for you.

{% hint style="warning" %}
The address holds a secret and is only shown this once. If it is lost, or may have been seen by someone else, select **Replace address** to make a new one. The old address stops working right away, so enter the new one in the ticketing system at the same time. **Turn off** removes the address without making a new one.
{% endhint %}

### How the callback is protected

The secret in the address is what lets the console tell that a call comes from your ticketing system. A ticketing system that can send its own headers can send the secret in an `X-Callback-Token` header instead of in the address, which keeps it out of the logs of the systems the call passes through.

The console does not take the word of a callback for more than which ticket it is about. It then asks the ticketing system, with the credentials of the connection, whether that ticket is closed, and only acknowledges the case when the ticketing system says so. Someone who got hold of the address can therefore not acknowledge a case whose ticket is open.

A call with a wrong secret, or for a connection without a callback address, is answered with status 404.
