---
description: >-
  This page gives an overview of how the Duplicati Console works together with
  other systems, such as an RMM or a PSA, and helps you choose between
  webhooks, the integration API and PSA tickets.
---

# Integrations

The Duplicati Console knows the status of every machine and backup in your organization. An integration brings that knowledge into the systems your team already works in: the status of a backup next to the device in your RMM, and a ticket in your PSA when a backup needs attention.

There are three ways to connect another system, and they can be combined:

| Integration                           | Direction                     | Use it for                                                                                            |
| ------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| [Webhooks](webhook-payload.md)        | The console calls your system | Getting each event as it happens, as structured JSON, in a system that can receive HTTP requests      |
| [Integration API](integration-api.md) | Your system calls the console | Reading the status of machines and backups, the open alert cases and the events, on your own schedule |
| [PSA tickets](psa-ticketing.md)       | The console works in your PSA | One ticket per problem in ConnectWise PSA, Autotask PSA or HaloPSA, without writing any code          |

## Choosing an integration

* **You use ConnectWise PSA, Autotask PSA or HaloPSA and want tickets.** Use [PSA tickets](psa-ticketing.md). The console creates a ticket when a problem is found, adds a note when it is reported again and closes the ticket when the backup is well again.
* **You want the backup status on each device in your RMM.** Use the [integration API](integration-api.md). Most RMMs can call an HTTP API on a schedule and show the answer on the device, and the machine list of the API is made for that.
* **You have another ticket system, an incident management tool or your own scripts.** Use a [webhook](webhook-payload.md) to be told when something happens, the [integration API](integration-api.md) to read the status when you want it, or both. The events you get from a webhook and from the API have the same shape, so the code that handles them can be shared.

## Alert cases

All three integrations build on [alert cases](alert-cases.md). An alert case follows one problem with one backup: it opens when the problem is first reported and closes when the backup is well again. That is what makes one ticket per problem possible, instead of one ticket per failed backup run.

Turn on alert cases under **Alert Center → Cases** before setting up PSA tickets, as a ticket is only created from a case. Webhooks and the integration API also work without cases, but then they carry the individual reports only.

## Organizations and sub-organizations

An integration that is set up in an organization can cover the organizations below it. A managed service provider with one sub-organization per customer therefore sets up the integration once, in its own organization:

* A notification channel, including a webhook and a PSA ticket channel, has an option to also send the events of sub-organizations. Each event names the organization it happened in.
* An API key reads its own organization and every organization below it.
* A PSA connection maps each organization to the company in the PSA that its tickets go to.

See [organization management](organizations-and-sub-organizations.md) for how to set up sub-organizations.

## The Integrations page

API keys and PSA connections are managed under **Settings → Integrations**, by an owner of the organization. Webhooks and the channels that create tickets are managed with the other notification channels, under **Alert Center → Settings → Channels**.

<figure><picture><source srcset="../.gitbook/assets/console-integrations-api-keys-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/console-integrations-api-keys-light.png" alt="The Integrations page in the settings, with the list of API keys"></picture><figcaption></figcaption></figure>

{% hint style="info" %}
The integration API and PSA tickets are Enterprise features, and a running Enterprise trial includes them. Without Enterprise, the **Integrations** page offers to upgrade. Webhooks are a notification channel of the Alert Center and need nothing more than the other channels do. If a subscription ends, the API keys and PSA connections are kept, and they work again when the organization has Enterprise again.
{% endhint %}
