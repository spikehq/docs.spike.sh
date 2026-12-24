---
description: >-
  Connect Jira Cloud to Spike with the Spike for Jira app. Link incidents to work items, sync status and priority both ways, and post incident updates as Jira comments.
---

# Jira Cloud

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-incident-card.png" alt="Jira ticket card on a Spike incident with PAY-482, its status In Progress, priority High, 3 comments, the assignee and Sync on"><figcaption><p>A linked Jira ticket on the incident page.</p></figcaption></figure>

Spike for Jira is the Spike app for Jira Cloud. It connects a Jira site to your Spike organisation. Then you can link incidents to Jira work items. Spike keeps their status and priority in sync, and posts incident updates as comments on the ticket.

## Overview

You can work from both sides. In Jira, the **Spike** panel on a work item creates and links incidents. In Spike, the incident page shows the linked tickets. This page covers:

* [Before you start](#before-you-start)
* [Connect a Jira site](#connect-a-jira-site)
* [Link your Jira account](#link-your-jira-account)
* [Work from Jira](#work-from-jira)
* [Work from Spike](#work-from-spike)
* [What syncs](#what-syncs)
* [Choose what syncs for each space](#choose-what-syncs-for-each-space)
* [Create incidents automatically](#create-incidents-automatically)
* [Disconnect a site](#disconnect-a-site)
* [Privacy](#privacy)
* [Troubleshooting](#troubleshooting)

---

## Before you start

You need:

* A Jira site admin, to install Spike for Jira and to open its admin page in Jira.
* A Spike admin, to confirm the connection in Spike.
* A Jira inbound integration in Spike, with a service and an escalation policy, to create incidents from Jira. Incidents created from Jira open on it. The site connects without one. See [Integrate Spike with Jira](../../integrations-guideline/integrate-spike-with-jira.md).

One Jira site connects to one Spike organisation. One Spike organisation can connect several Jira sites.

---

## Connect a Jira site

1. In the Spike dashboard, go to **Integrations** and open **Jira Cloud**.
2. Click **Install Spike for Jira**. The [Atlassian Marketplace](https://marketplace.atlassian.com/apps/138846336/spike) opens. A Jira site admin installs the app on your Jira site.
3. In Jira, the Jira admin goes to **Jira settings → Apps → Spike**. The admin page shows **Connect this Jira site to Spike**.
4. The Jira admin clicks **Connect to Spike**. Spike opens in a new tab.
5. A Spike admin checks the site and the organisation and clicks **Connect**.
6. Back in Jira, the admin page shows **Connected**. It checks for about a minute after you click **Connect to Spike**. If the Spike admin confirms later, reload the page.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-connect-confirm.png" alt="Spike dialog Connect acme-robotics to Acme Robotics? with Cancel and Connect"><figcaption><p>A Spike admin confirms the Jira site.</p></figcaption></figure>

{% hint style="info" %}
The connect link expires after 10 minutes. If it expires, click **Connect to Spike** again in Jira to get a new one.
{% endhint %}

The site connects without a Jira inbound integration. Until your organisation has one, the **Jira Cloud** page shows **Create a Jira inbound integration so people can raise incidents from Jira**. Click **Create Jira inbound integration** and give it a service and an escalation policy.

### Connect from Spike

When Spike for Jira is installed on a site that Spike matches to your organisation, the admin page in Jira shows **Waiting for a Spike admin**. In Spike, the **Jira Cloud** page lists the site as **Not connected**. A Spike admin clicks **Connect** in the page header to connect it.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-spike-page.png" alt="Jira Cloud page in Spike with 1 site connected, the tabs Configure and Create incidents automatically, the Jira sites card and the Your Jira accounts card"><figcaption><p>The Jira Cloud page in Spike lists your Jira sites and your linked Jira accounts.</p></figcaption></figure>

To add another Jira site, install Spike for Jira on that site and connect it the same way.

---

## Link your Jira account

To search and link incidents from Jira, each person links their Jira account to their Spike account once per Jira site.

1. In Jira, open the **Spike** panel on any work item and click **Link incident**.
2. Under **Connect your Spike account**, click **Connect**. Spike opens in a new tab.
3. Spike asks **Link *name*'s Jira account?** Click **Link**.
4. Back in Jira, click **I've confirmed**.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-link-account-confirm.png" alt="Spike dialog Link Joshua Mullins's Jira account? for acme-robotics.atlassian.net with Cancel and Link"><figcaption><p>Spike asks you to confirm the link.</p></figcaption></figure>

Only members of the Spike organisation that connected the site can link a Jira account.

To unlink, click **Unlink** beside **Linked as *name*** in Jira. Or, in Spike, go to **Integrations** → **Jira Cloud** and click **Unlink** under **Your Jira accounts**.

---

## Work from Jira

Open a work item in Jira. The **Spike** panel lists the incidents linked to it, with their status and priority.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-issue-panel.png" alt="Spike panel in Jira with 1 linked · 1 open, the incident SPIK-538 Triggered and P1 Urgent, Sync on, and the buttons Create incident and Link incident"><figcaption><p>The Spike panel on a Jira work item.</p></figcaption></figure>

### Create an incident

1. Click **Create incident**.
2. Check the **Incident title**. It starts with the work item's summary.
3. If your organisation has more than one Jira inbound integration, pick one under **Integration**.
4. Click **Create incident on Spike**.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-create-incident-modal.png" alt="Create Spike incident dialog with the incident title, three Jira inbound integrations to choose from and Create incident on Spike"><figcaption><p>Create a Spike incident from a work item.</p></figcaption></figure>

Spike creates the incident on that integration, with the priority that matches the work item's Jira priority. It links the work item to the incident with sync on.

A work item can have one open incident created from it. While that incident is triggered or acknowledged, the panel does not offer **Create incident**. Incidents that you only linked do not count.

### Link an incident

1. Click **Link incident**.
2. Type at least 2 characters: an incident ID or a word from the title. The search finds open and resolved incidents.
3. Pick the incident.

### Unlink or stop sync

* Click **Sync on** on a linked incident to stop syncing it. Click **Sync off** to start again.
* Click the unlink icon to unlink the incident. The incident stays in Spike and the work item stays in Jira.

---

## Work from Spike

When an incident has Jira tickets, the incident page shows them in the **Jira ticket** card. The card shows each ticket's status, priority, assignee and number of comments. Spike reads the tickets from Jira when you open the page, and Jira's changes keep the card current.

* **Refresh** reads the tickets from Jira again.
* **Link a Jira ticket** links one more ticket. Enter a **Ticket key or link**, like `KAN-12`. If your organisation has several Jira sites and you enter a key, also pick the **Jira site**.
* **Sync on** and **Sync off** turn sync on or off for one ticket. With sync off, Spike ignores changes to that ticket both ways.
* The unlink icon asks **Unlink *key*?** "The ticket stays in Jira. Spike stops syncing it with this incident."

To create a new ticket from an incident, use **Create ticket** on the incident page. With Spike for Jira connected, Spike links the new ticket to the incident.

The incident's activity log records Jira changes, like "Priya Sharma moved PAY-482 to In Progress" or "PAY-482 was linked via Jira by Ana Oliveira".

---

## What syncs

Sync works when the incident has one ticket with sync on.

| Change | Spike → Jira | Jira → Spike |
| --- | --- | --- |
| Status | Acknowledged moves the ticket to an in-progress status. Resolved moves it to a done status. If the incident fires again after the ticket is done, the ticket moves back to a to-do status. | A ticket moved to an in-progress status acknowledges the incident. A ticket moved to a done status resolves it. A move to a to-do status changes nothing. |
| Priority | P1 → Highest, P2 → High, P3 → Medium, P4 → Low, P5 → Lowest. | Highest → P1, High → P2, Medium → P3, Low → P4, Lowest → P5. A custom Jira priority changes nothing. |
| Comments | Spike posts a comment when the incident is acknowledged or resolved, and for each note on the incident. A note longer than 2,000 characters is cut, with a link to the incident. | The card counts people's comments on the ticket. Spike does not copy them. |

When someone deletes a linked work item in Jira, Spike takes it off the incident and logs it.

### Incidents with several tickets

An incident can have up to 20 Jira tickets. When two or more of them have sync on:

* Spike stops updating Jira. Status, priority and comments no longer go to the tickets.
* The first ticket to move to an in-progress status acknowledges the incident.
* The incident resolves when all tickets with sync on are done. The card shows "*n* of *m* done · resolves when all are done".
* Only the first ticket with sync on sets the incident's priority.

{% hint style="warning" %}
Spike shows this note before you link a second ticket: "With two or more tickets, the incident resolves when all are done, and Spike stops updating Jira."
{% endhint %}

---

## Choose what syncs for each space

A Jira admin chooses what syncs for each Jira space on the Spike for Jira admin page, in **Jira settings → Apps → Spike**.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-admin-sync.png" alt="Spike for Jira admin page in Jira, Connected, on the Sync tab, with a switch and a settings icon for each Jira space"><figcaption><p>The Sync tab on the Spike for Jira admin page.</p></figcaption></figure>

* Turn a space's switch off to stop all sync for its work items. Spaces with sync off move under **Sync off**.
* Click the settings icon of a space to choose **Status**, **Priority** and **Comments**, then click **Save**.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-admin-space-settings.png" alt="Space settings dialog with the Sync checkboxes Status, Priority and Comments, and Save"><figcaption><p>Choose what syncs for one space.</p></figcaption></figure>

Spaces sync status, priority and comments by default. When a Jira admin saves a change on this page, Spike emails your Spike organisation's admins.

---

## Create incidents automatically

Spike for Jira can open an incident for each new work item in the spaces and work types you choose. You set this up in Jira.

1. In Spike, make sure you have a Jira inbound integration. The **Create incidents automatically** tab on the **Jira Cloud** page lists them. Click **Create integration** to add one.
2. In Jira, go to **Jira settings → Apps → Spike** and open the **Create incidents automatically** tab.
3. Click **Add new connection**.
4. Pick the **Space**, its **Work types** and the Jira inbound integration under **Send to**.
5. Click **Save**.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-admin-add-connection.png" alt="Add new connection dialog with the fields Space, Work types and Send to, and the link Create inbound integration in Spike"><figcaption><p>Add a connection on the Spike for Jira admin page.</p></figcaption></figure>

Each new work item of those types opens an incident on that integration. Spike links the work item to the incident with sync on.

<figure><img src="../../.gitbook/assets/collaboration/jira-cloud-admin-create-incidents.png" alt="Create incidents automatically tab in Jira with connections grouped by integration and an On switch for each space"><figcaption><p>Each connection has its own switch.</p></figcaption></figure>

{% hint style="info" %}
Create incidents applies to new work items only. Work items that exist already do not open incidents.
{% endhint %}

---

## Disconnect a site

From Spike, go to **Integrations** → **Jira Cloud** and click **Disconnect** on the site. From Jira, a Jira admin clicks **Disconnect** on the Spike for Jira admin page. Both ask you to type `disconnect` to confirm.

Spike stops syncing with the site. Links between incidents and work items stay. Everyone's Jira account links for that site are removed. You can connect the site again later.

If someone uninstalls Spike for Jira from the Jira site, Spike disconnects the site. The **Jira Cloud** page lists it as **Not connected**.

---

## Privacy

Spike for Jira asks Jira for these permissions:

| Scope | What Spike uses it for |
| --- | --- |
| `read:jira-work`, `write:jira-work` | Reads linked work items. Moves their status, sets their priority and adds comments. Creates tickets from incidents. |
| `read:jira-user` | Shows the name of the Jira user who made a change. |
| `read:board-scope:jira-software`, `read:project:jira`, `read:sprint:jira-software` | Lists boards and sprints when you create a ticket from Spike. |
| `storage:app` | Stores short-lived data that guards the app's requests. |
| `report:personal-data` | Reports the Jira users that Spike stores, as Atlassian requires. |

When Atlassian reports that a Jira user closed their account, Spike replaces that user's name with "Former Jira user".

When Spike creates an incident from a work item, it keeps the work item's ID, key and link, and its summary, work type, space and priority, as the incident's payload. It does not keep the description, the comments or the people on the work item.

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| **Waiting for a Spike admin** | Spike for Jira is installed, but no Spike admin has confirmed the site. | A Spike admin clicks **Connect** on the **Jira Cloud** page in Spike. |
| "Another Spike organisation has already connected this Jira site." | The site belongs to another Spike organisation. | Disconnect it there first, then connect it here. |
| **Create a Jira inbound integration so people can raise incidents from Jira** | The site is connected, but your organisation has no Jira inbound integration that can take incidents. | Click **Create Jira inbound integration** and give it a service and an escalation policy. |
| "This link is not valid or has expired. Start again from Jira." | The account link is older than 10 minutes. | Start again from the **Spike** panel in Jira. |
| No **Create incident** in the Spike panel | An incident created from this work item is still open. | Resolve that incident, or link another incident. |
| Spike does not update the ticket | The incident has two or more tickets with sync on, the ticket's sync is off, or the space's sync is off. | Unlink extra tickets, turn **Sync on**, or check the space on the admin page. |

---

## FAQs

### Does sync work with custom Jira workflows?

Yes. Spike uses Jira's status categories (to do, in progress and done), not the status names.

### Can I create incidents from Jira with a Jira Automation rule?

Yes. See [Integrate Spike with Jira](../../integrations-guideline/integrate-spike-with-jira.md). With Spike for Jira you can also [create incidents automatically](#create-incidents-automatically) without an Automation rule.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
