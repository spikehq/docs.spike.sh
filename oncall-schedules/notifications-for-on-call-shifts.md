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

To enable:

1. Visit [On-call notifications in settings](https://app.spike.sh/settings/personal-on-call).
2. Enable notifications separately for **Shift Start** and **Shift End**.
3. Once saved, the settings apply to all on-call schedules you are part of.

{% hint style="info" %}
You can override these per schedule. Visit **On-call > Settings > My alerts**.
{% endhint %}

When more than one person is on call on the schedule, the notification names the others and your position, for example "As Primary, with Ben and Cleo." See [More than one person on call](more-than-one-person-on-call.md).

## Team notifications

<figure><img src="../.gitbook/assets/oncall/oncall-notifications-slack-1.png" alt="Slack notifications for on-call shift start and end"><figcaption><p>Slack notifications when any team member's shift starts or ends.</p></figcaption></figure>

Spike notifies a shared channel when any team member starts or ends their shift. This works with Slack, Microsoft Teams, and Discord. When a position has a name, the message names it after the person, for example "Ana Silva is on-call for Backend as Primary".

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

The webhook payload includes details about the on-call schedule and the shift member.

- `users` lists everyone on call on the schedule after the change, in position order. Each person has a `position` (0-based, so Position 1 is `0`) and a `positionLabel` (the position's name, or `null`).
- `oncall.shift.position` and `oncall.shift.positionLabel` name the position of the person in `user`.

For a schedule with one person on call, `users` holds one person, in position `0`. See [More than one person on call](more-than-one-person-on-call.md).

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
  "users": [
    {
      "id": "660bb3f8324701c2f2e24c98",
      "firstName": "John",
      "lastName": "Doe",
      "email": "johndoe@example.com",
      "position": 0,
      "positionLabel": "Primary"
    },
    {
      "id": "660bb3f8324701c2f2e24c99",
      "firstName": "Jane",
      "lastName": "Roe",
      "email": "janeroe@example.com",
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
      "position": 0,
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
  "users": [ <-- everyone on call after John's shift ended
    {
      "id": "660bb3f8324701c2f2e24c99",
      "firstName": "Jane",
      "lastName": "Roe",
      "email": "janeroe@example.com",
      "position": 0,
      "positionLabel": "Primary"
    },
    {
      "id": "660bb3f8324701c2f2e24c9a",
      "firstName": "Sam",
      "lastName": "Lee",
      "email": "samlee@example.com",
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
      "position": 0,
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

## Related

* [Shift reminders](shift-reminders.md)
