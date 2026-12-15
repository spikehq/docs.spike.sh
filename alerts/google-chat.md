---
description: >-
  The Spike app for Google Chat posts incident alerts to your spaces. Acknowledge, resolve and add notes from the card, see who is on call, declare incidents, and ask Spike in plain words.
---

# Google Chat

<figure><img src="../.gitbook/assets/google-chat/google-chat-incident-card.png" alt="Incident card from Spike in a Google Chat space, with the Acknowledge, Resolve and Add note buttons"><figcaption><p>An incident card in a Google Chat space.</p></figcaption></figure>

## Overview

The Spike app for Google Chat brings incidents and on-call into the spaces where your team already talks. It posts incident alerts as cards, and responders act on them in place. It also tells you who is on call, declares incidents, and answers questions you ask in your own words. This page covers:

* [Install and connect](#install-and-connect)
* [Link your account](#link-your-account)
* [Incident alerts in a space](#incident-alerts-in-a-space)
* [On-call shift messages](#on-call-shift-messages)
* [Commands](#commands)
* [Ask Spike](#ask-spike)
* [Link previews](#link-previews)
* [Turn off notifications and disconnect](#turn-off-notifications-and-disconnect)
* [Troubleshooting](#troubleshooting)

---

## Install and connect

Search for "Spike" in the Google Chat app finder or in the Google Workspace Marketplace. If your Google Workspace admin restricts Chat apps, ask them to allow Spike.

A space must be connected to your Spike organization before Spike can post there. Pick one of two ways. Both need someone who can log in to Spike.

{% tabs %}
{% tab title="From the Spike dashboard" %}
1. In Spike, open **Integrations** and select **Google Chat**.
2. Click **Connect spaces**. Spike takes you to Google to sign in.
3. Grant both permissions. Spike asks Google for permission to:
   * See the Google Chat spaces you're in.
   * Add Spike to a space, or remove it. Spike can't read your messages.
4. Spike lists your spaces under **Your spaces**. Click **Add Spike** next to each space you want.

<figure><img src="../.gitbook/assets/google-chat/google-chat-connect-a-space.png" alt="Google Chat page in the Spike dashboard, with the Connect a space card and the Connect spaces button"><figcaption><p>Click Connect spaces on the Google Chat page.</p></figcaption></figure>

Spike joins the space and marks it **Connected**. Signing in also links your Google account to your Spike user, if it is not linked yet. See [Link your account](#link-your-account).

Access to your spaces lasts about an hour. To switch Google accounts, click **Use another account**.
{% endtab %}

{% tab title="From Google Chat" %}
1. Open the space in Google Chat and add the Spike app to it. Spike posts **Welcome to Spike**.
2. Click **Connect this space** on the welcome, or run `/connect` in the space.
3. Spike answers only you, with a **Connect in Spike** button. The link works once and expires in 10 minutes.
4. Log in to Spike if asked. Check the space and organization names, then click **Connect space**.

Opening the link connects nothing. Only the **Connect space** button does.
{% endtab %}
{% endtabs %}

<!-- SCREENSHOT: connect-spaces — the dashboard page "Connect Google Chat spaces" after signing in with Google, with "Your spaces" showing one space marked Connected and two with an "Add Spike" button -->

{% hint style="info" %}
A space belongs to one Spike organization. If a space is connected to another organization, someone in that organization must disconnect it first.
{% endhint %}

---

## Link your account

Every action you take from Google Chat runs as your own Spike user, with your team permissions. So Spike must know which Google account is yours. Link it once, in either way:

* **Sign in with Google from the dashboard**, as described above.
* **Run `/connect` in your direct message with Spike.** Click **Link in Spike**, log in, and click **Link account**. The welcome in a new direct message with Spike also has this button.

If you click a card button or run a command before you link, Spike answers only you with **Link your Spike account first** and a **Link in Spike** button. Nothing changes on the incident.

To see or remove the link, open your account settings in Spike, go to **Slack & messaging**, and find **Google Chat**.

---

## Incident alerts in a space

Add a connected space to an [escalation policy](../escalations/introduction-to-escalations.md):

1. Open **Escalations** and edit a policy.
2. Add an alert to a level and choose **Google Chat**. To alert a space together with other channels in the same level, click **Add simultaneous alert**.
3. Pick the space.

<figure><img src="../.gitbook/assets/google-chat/google-chat-escalation-level.png" alt="Escalation policy in Spike with a Google Chat alert to a space at Level 1"><figcaption><p>Level 1 of an escalation policy alerts a Google Chat space.</p></figcaption></figure>

When an incident reaches that level, Spike posts a card in the space. The card shows:

* The incident title, linked to the incident in Spike.
* **New Incident** and the incident ID. After the incident reopens, this reads **Repeated Incident**.
* The status in colour: **TRIGGERED**, **ACKNOWLEDGED** or **RESOLVED**, with the name of the person who acknowledged or resolved it.
* The integration, [priority and severity](../incidents/priority-and-severity.md), when they are set.
* The responders, and up to five links.

When anyone changes the incident in Spike, by phone, in Slack or anywhere else, Spike updates the card in every space it was posted to.

### Actions on the card

The buttons depend on the status.

| Status | Buttons |
| --- | --- |
| Triggered | **Acknowledge**, **Resolve**, **Add note** |
| Acknowledged | **Unacknowledge**, **Resolve**, **Add note** |
| Resolved | **Add note** |

**Add note** opens a dialog. Write the note, and turn on **Resolution note** if it says how the incident was resolved.

The **⋯** button opens a menu with more actions.

| Menu item | What it does | Shown when |
| --- | --- | --- |
| **Escalate** | Moves the incident to the next level of its escalation policy. | The incident runs an escalation policy and is not resolved. |
| **Change escalation policy** | Opens a dialog to pick another policy. | The incident runs an escalation policy and is not resolved. |
| **Add escalation policy** | Opens a dialog to pick a policy for the incident. | The incident pages people directly and runs no policy, and it is not resolved. |
| **Set priority** | Opens a dialog to pick P1 to P5. | Always |
| **Set severity** | Opens a dialog to pick SEV1 to SEV3. | Always |
| **Add me as responder** | Adds you as a responder on the incident. | Always |
| **Open in Spike** | Opens the incident in the dashboard. | Always |

<figure><img src="../.gitbook/assets/google-chat/google-chat-incident-card-acknowledged.png" alt="Acknowledged incident card in Google Chat, with the name of the person who acknowledged it and the Unacknowledge, Resolve and Add note buttons"><figcaption><p>The card after someone acknowledges the incident.</p></figcaption></figure>

{% hint style="info" %}
An escalation policy is optional on an incident. An incident that only [pages people](../incidents/paging-people.md) has no next level, so its menu shows **Add escalation policy** in place of **Escalate**. If you add or change the policy of an acknowledged incident, the policy starts from its first level and the incident moves back to Triggered.
{% endhint %}

Your Spike team permissions apply to every action. If you may not act on the incident, Spike tells only you, and the incident does not change.

---

## On-call shift messages

Spike can post a message when an on-call shift starts or ends. See also [Notifications for on-call shifts](../oncall-schedules/notifications-for-on-call-shifts.md).

* **To a space, for the whole organization.** Open **Integrations**, select **Google Chat**, and under **On-call notifications** pick a space for **Shift start** and for **Shift end**.
* **To a space, for one schedule.** Open the schedule's settings, go to **Google Chat**, and add spaces under **When a shift starts** and **When a shift ends**.
* **To you, in your direct message with Spike.** Open your account settings, go to **On-call alerts**, and turn on **Google Chat**. For one schedule, open the schedule's settings and go to **My alerts**. This needs a linked account, and Spike must be in a direct message with you.

Spike sends one message per space, with one line per schedule:

> **Charlie** is now on-call for Day & Night Shift. **Kaushik**'s shift has ended.

The schedule name links to the schedule. When the schedule names on-call positions, the position follows the name, like "**Charlie** (Primary)".

In your direct message, the message reads "You are now on-call for Day & Night Shift." or "Your shift has ended for Day & Night Shift."

<!-- SCREENSHOT: shift-message — a shift change message in a space, in plain text, like "Charlie is now on-call for Day & Night Shift. Kaushik's shift has ended." -->

{% hint style="info" %}
Spike posts shift messages only to a space that is connected to your organization.
{% endhint %}

---

## Commands

{% tabs %}
{% tab title="Commands in Google Chat" %}
* **`/oncall`** or **`/oncall now`**: Who is on call now, on your teams' schedules, and when each shift ends.
* **`/oncall me`**: The shifts you are on right now.
* **`/oncall next`**: Who is on call next, and from when.
* **`/create-incident`**: Opens the **Declare an incident** dialog.
* **`/connect`**: In a space, connects the space. In your direct message with Spike, links your account.
* **`/disconnect`**: In a space, disconnects the space. In your direct message with Spike, unlinks your account.
* **`/help`**: Lists what Spike can do.
{% endtab %}
{% endtabs %}

You can also type `oncall`, `help`, `connect` or `disconnect` without the slash, in your direct message with Spike or after an @mention of Spike in a space.

`/oncall` and `/create-incident` need a linked account. In a space, they also need the space to be connected to your organization.

### Who is on call

A schedule can have several people on call at once. `/oncall` lists all of them. When the schedule names its positions, the position follows the name, like "Ann (Primary)". Times are in your time zone.

<figure><img src="../.gitbook/assets/google-chat/google-chat-oncall-me.png" alt="Your shifts card in Google Chat, the answer to the /oncall me command"><figcaption><p><code>/oncall me</code> shows the shifts you are on right now.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/google-chat/google-chat-oncall-now.png" alt="On call now card in Google Chat, listing who is on call on each schedule and until when"><figcaption><p>/oncall now shows who is on call on each schedule.</p></figcaption></figure>

### Declare an incident

Run `/create-incident` and fill in the dialog:

* **Title**: required.
* **Details**: optional.
* **Integration**: one of your teams' integrations.
* **Page people (optional)**: pick any number of people. The people you pick are paged in place of the integration's escalation policy.

Click **Declare**. Spike confirms with "Declared incident" and the incident ID.

<figure><img src="../.gitbook/assets/google-chat/google-chat-create-incident.png" alt="Declare an incident dialog in Google Chat, with Title, Details, Integration and Page people"><figcaption><p>Declare an incident from Google Chat.</p></figcaption></figure>

---

## Ask Spike

You can ask Spike in your own words. Send a message in your direct message with Spike, or mention `@Spike` in a connected space.

| What you can ask | Example |
| --- | --- |
| List incidents | `show the open incidents` or `show my open incidents` |
| Show one incident | `what is the status of sre-58?` |
| Declare an incident | `create an incident: checkout is returning 500s` |
| Acknowledge, unacknowledge or resolve | `acknowledge sre-58` |
| Set priority or severity | `make sre-58 P1` |
| Add a note | `add a note to sre-58: restarted the worker` |
| Add yourself as a responder | `add me as responder on sre-58` |
| See who is on call | `who is on call?` |
| See your own shifts | `when am I on call?` |

<figure><img src="../.gitbook/assets/google-chat/google-chat-ask-spike.png" alt="Spike answering a mention in a Google Chat space with a list of open incidents, each ID linked"><figcaption><p>Mention Spike in a space and ask in plain words.</p></figcaption></figure>

### Boundaries

* **Whose permissions apply:** Spike acts as you, the linked Spike user who sent the message, with your permissions. It can do nothing that you could not do yourself.
* **One message at a time:** Spike reads only the message you send it. It does not read earlier messages, the thread or the rest of the space. Name the incident by its ID, like `sre-58`.
* **Shared spaces:** everyone in a space reads the answer. So in a space, Spike leaves out incidents of private teams. In your direct message with Spike, it shows them.
* **What it cannot do:** on-call overrides, muting, adding or removing other responders, escalating, status pages, and schedule or account settings. Use the Spike dashboard for those.

---

## Link previews

Paste a link to a Spike incident, like `https://app.spike.sh/incidents/sre-58`, in a connected space. Spike shows the incident card under the message.

Spike previews a link only when:

* The person who posted it has a linked account.
* The space is connected to their organization.
* They can see the incident in Spike.

Spike never previews an incident of a private team, because everyone in the space sees the preview.

---

## Turn off notifications and disconnect

| To stop | Do this |
| --- | --- |
| Incident cards in one space | Remove the Google Chat alert from the escalation policy. |
| Everything in one space | Run `/disconnect` in the space, or remove Spike from the space. In Spike, you can also click **Disconnect space** next to the space on the Google Chat page. |
| Shift messages in a space | Clear **Shift start** and **Shift end** on the Google Chat page, or remove the space in the schedule's **Google Chat** settings. |
| Shift messages to you | Turn off **Google Chat** under **On-call alerts** in your account settings, or in the schedule's **My alerts** settings. |
| Everything Spike sends to you | Run `/disconnect` in your direct message with Spike. This unlinks your account. |

{% hint style="warning" %}
When you disconnect a space, Spike stops posting alerts and on-call messages there. Escalation levels that post to the space stop reaching it. Run `/connect` in the space to connect it again.
{% endhint %}

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| **Link your Spike account first** | Your Google account is not linked. | Click **Link in Spike**, or run `/connect` in your direct message with Spike. |
| "This space is not connected to Spike yet. Run /connect to connect it." | The space is not connected to a Spike organization. | Run `/connect` in the space, or connect it from the dashboard. |
| "This space is connected to a different Spike organization than yours" | Your account and the space belong to different organizations. | Use a space that is connected to your organization. |
| "This link expired. Run /connect again in Google Chat." | The link is older than 10 minutes, or it was already used. | Run `/connect` again. |
| "This Google account is already linked to another Spike user." | Another Spike user linked this Google account. | That user runs `/disconnect` in their direct message with Spike. Then run `/connect` again. |
| **Connected to another organisation** on the Connect spaces page | The space belongs to another Spike organization. | Someone in that organization disconnects it first. |
| "Your Google Workspace admin may have blocked Spike, or you can't add apps to this space." | Your Workspace blocks the app, or you cannot add apps to this space. | Ask your Google Workspace admin to allow Spike in Google Chat. |
| "Google sign-in was cancelled or permissions weren't granted" | The sign-in was cancelled, or a permission was not granted. | Click **Sign in with Google** again and grant both permissions. |
| "Your Google sign-in has ended. Sign in again to keep adding spaces." | The hour of access passed. | Sign in again. |
| "None of your teams has an integration to raise an incident on." | You are on no team that has an integration. | Join a team that has an integration, or add an integration to your team. |
| "You are not a member of a team this incident belongs to." | Your team permissions do not let you act on this incident. | Ask a member of that team to act, or join the team. |
| The Google Chat switch for shift alerts is off and cannot be turned on | Your Google account is not linked. | [Link your account](#link-your-account), then turn it on. |
| Shift messages to you never arrive | Spike learns where your direct message is when you add Spike to it. If you linked from the dashboard and the direct message already existed, Spike does not know it. | Remove Spike from your direct message, then start a new one with Spike. |
| No card arrives in a space | The escalation policy has no Google Chat alert for that space, or the space was disconnected. | Check the policy, and the **Connected spaces** list on the Google Chat page. |

---

## FAQs

### Does Spike read our messages?

No. Spike receives only what you send to it: a direct message, a message that mentions `@Spike`, a command, or a click on one of its cards. It does not read other messages in your spaces.

### Does Spike keep access to my Google account?

No. The Google sign-in on the dashboard gives Spike access to your list of spaces for about an hour. Spike remembers which Google Chat account is yours, so that card buttons act as you.

### Can anyone in the space act on an incident?

No. A person needs a linked Spike account, and the same team permissions as in the Spike dashboard. Someone with no linked account is asked to link it first.

### Can I change how incident titles read in Google Chat?

Yes, if AI titles are switched on for your organization. Open **Integrations**, select **Google Chat**, and use **AI title voice**. The setting applies to every alert Spike posts to Google Chat.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
