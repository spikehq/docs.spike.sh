---
description: "Spike notifies you when your on-call shift starts or ends, across both personal channels and shared team channels."
---

<figure><img src="../.gitbook/assets/oncall/oncall-notifications--cover.png" alt="On-call shift notifications on Spike"><figcaption></figcaption></figure>

# Notifications for on-call shifts

Spike notifies you when your on-call shift starts or ends. Personal notifications go directly to you. Team notifications go to shared channels like Slack, Teams, and Discord.

Want a heads-up before your shift, not just when it starts? Set up [shift reminders](shift-reminders.md) — for example, a week before your shift starts — by email, push, Slack or Microsoft Teams.

## Personal notifications

<figure><img src="../.gitbook/assets/oncall/oncall-notifications-personal-1.png" alt="Personal on-call shift notification settings"><figcaption><p>Personal notification settings for shift start and end.</p></figcaption></figure>

Spike sends personal notifications via phone call, SMS, WhatsApp, Telegram, and Email when your shift starts or ends.

When you go on call beside other people, the shift start notice adds a sentence naming your position and who you are on call with — *"As Primary, with Damanpreet and Aditi."* When the position has no name, it reads *"With Damanpreet."* A person on call alone gets exactly the notice they always got.

To enable:

1. Visit [On-call notifications in settings](https://app.spike.sh/settings/personal-on-call).
2. Enable notifications separately for **Shift Start** and **Shift End**.
3. Once saved, the settings apply to all on-call schedules you are part of.

{% hint style="info" %}
You can override these per schedule. Visit **On-call > Settings > My alerts**.
{% endhint %}

## Team notifications

<figure><img src="../.gitbook/assets/oncall/oncall-notifications-slack-1.png" alt="Slack notifications for on-call shift start and end"><figcaption><p>Slack notifications when any team member's shift starts or ends.</p></figcaption></figure>

Spike notifies a shared channel when any team member starts or ends their shift. This works with Slack, Microsoft Teams, and Discord.

The message names the person's position where there is one: *"Amar is on-call for London L1 as Primary"*.

To enable:

1. Visit [Slack settings under Organisation > Alerts](https://app.spike.sh/settings/general/alerts).
2. Select one or more channels to receive notifications.
3. Once saved, all members in the selected channels receive shift start and end updates.

Similar settings are available for Microsoft Teams and Discord.

{% hint style="info" %}
Slack and Microsoft Teams notifications can be overridden per schedule under the schedule's settings.
{% endhint %}

## Webhook trigger on shift rotations

<figure><img src="../.gitbook/assets/oncall/oncall-notifications-webhook-1.png" alt="Webhook triggers for on-call shift start and end"><figcaption><p>Webhook payloads for shift start and end events.</p></figcaption></figure>

Configure outbound webhooks to trigger on shift rotations using POST, PUT, or GET requests. Spike sends a webhook each time a shift starts or ends, with a separate request for each event.

If one shift ends and another begins immediately, Spike triggers both the end and start webhooks in quick succession. Each has its own payload.

A person who stays on call across a handoff — which is what the **one at a time** handoff style does — keeps one continuous shift. No end or start webhook fires for them at that handoff.

The webhook payload includes details about the on-call schedule and the shift member. It also carries a top-level `users` array with everyone on call on that schedule, and the `position` each of them holds.

{% hint style="info" %}
`position` is **zero-based**: `0` is the seat the dashboard calls "Position 1". `positionLabel` is the name given to that position, or `null` when it has none.
{% endhint %}

{% tabs %}
{% tab title="Shift starts payload" %}
```
{
  "event_type": "oncall_shift_start", <---- EVENT DIFFERS
  "organization": {
    "id": "65f15fd64171a1487c4fe666",
    "name": "spike"
  },
  "user": {
    "id": "660bb3f8324701c2f2e24c98",
    "firstName": "John",
    "lastName": "Doe",
    "email": "johndoe@example.com"
  },
  "users": [                           <-- everyone on call on this schedule
    {
      "id": "660bb3f8324701c2f2e24c98",
      "firstName": "John",
      "lastName": "Doe",
      "email": "johndoe@example.com",
      "position": 0,                     <-- zero-based: "Position 1" in the dashboard
      "positionLabel": "Primary"
    },
    {
      "id": "6712a4c1b8e0f4471c3a0d55",
      "firstName": "Aditi",
      "lastName": "Rao",
      "email": "aditi@example.com",
      "position": 1,
      "positionLabel": "Secondary"
    }
  ],
  "oncall": {
    "id": "67a20db2c9f79829b51fbf80",
    "name": "Weekday after office hours rotation",
    "url": "https://app.spike.sh/on-calls/67a20db2c9f79829b51fbf80", <-- permalink
    "shift": {
      "id": "67f3c5e9f6dd8715782cc7b2",
      "start": "2025-05-26T10:23:20.294Z", <-- times in UTC
      "end": "2025-05-26T18:30:00.000Z",
      "position": 0,                       <-- the position this shift is for
      "positionLabel": "Primary"
    }
  }
}
```
{% endtab %}

{% tab title="Shift end payload" %}
```
{
  "event_type": "oncall_shift_end", <---- EVENT DIFFERS
  "organization": {
    "id": "65f15fd64171a1487c4fe666",
    "name": "spike"
  },
  "user": {
    "id": "660bb3f8324701c2f2e24c98",
    "firstName": "John",
    "lastName": "Doe",
    "email": "johndoe@example.com"
  },
  "users": [                           <-- everyone on call on this schedule
    {
      "id": "660bb3f8324701c2f2e24c98",
      "firstName": "John",
      "lastName": "Doe",
      "email": "johndoe@example.com",
      "position": 0,                     <-- zero-based: "Position 1" in the dashboard
      "positionLabel": "Primary"
    },
    {
      "id": "6712a4c1b8e0f4471c3a0d55",
      "firstName": "Aditi",
      "lastName": "Rao",
      "email": "aditi@example.com",
      "position": 1,
      "positionLabel": "Secondary"
    }
  ],
  "oncall": {
    "id": "67a20db2c9f79829b51fbf80",
    "name": "Weekday after office hours rotation",
    "url": "https://app.spike.sh/on-calls/67a20db2c9f79829b51fbf80", <-- permalink
    "shift": {
      "id": "67f3c5e9f6dd8715782cc7b2",
      "start": "2025-05-26T10:23:20.294Z", <-- times in UTC
      "end": "2025-05-26T18:30:00.000Z",
      "position": 0,                       <-- the position this shift is for
      "positionLabel": "Primary"
    }
  }
}
```
{% endtab %}
{% endtabs %}

## FAQs

### Can I receive on-call shift notifications via multiple channels?

Yes. You can enable phone calls, SMS, WhatsApp, Telegram, and Email for personal notifications. Team notifications can go to Slack, Microsoft Teams, and Discord simultaneously.

### Are on-call notifications available on all plans?

Yes, on-call notifications are available on all plans.

### Can I disable notifications for a specific on-call schedule?

Yes. Visit **On-call > Settings > My alerts** to override notification settings per schedule.

### Do on-call notifications count toward my monthly alert quota?

Yes. For plans with a monthly alert limit, on-call shift notifications count toward that quota.

### Will I be told who else is on call with me?

Yes, when your layer puts [several people on call at once](multiple-people-on-call-at-once.md). The shift start notice names your position and the other people on call. Shift notices still go out per person, one each.

### Do I get a new notification at every handoff?

No. On the **one at a time** handoff style you stay on call across the handoff as one continuous shift, so you are not notified again halfway through.

## Related

* [Shift reminders](shift-reminders.md)
* [Multiple people on call at once](multiple-people-on-call-at-once.md)
