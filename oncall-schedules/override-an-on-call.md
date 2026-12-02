---
description: "On-call overrides assign temporary, one-time shift coverage for a member without changing the underlying schedule."
---

# On-call overrides

<figure><img src="../.gitbook/assets/oncall/override-cover.png" alt="On-call overrides on Spike"><figcaption></figcaption></figure>

Overrides are one-time, non-recurring adjustments. Use them when someone needs short-term coverage without altering the schedule itself.

{% hint style="info" %}
An override **stands someone in for a place in the rotation. It never adds an extra person on call.** If a layer puts two people on call at once, it still puts two people on call during an override — one of them is the stand-in.
{% endhint %}

## Adding an override

From your [on-call schedule](https://app.spike.sh/on-calls), press `O` or click **Override**. Add the team member's name, start and end time, and an optional comment for context. Save to apply.

There are two ways to use overrides:

{% tabs %}
{% tab title="Cover a user's shift" %}
The override replaces a specific member's on-call time. In the example below, Chen Taylor covers Maya Khan's shift from June 18th, 2026 (9:00 AM) to June 19, 2026 (9:00 AM).

<figure><img src="../.gitbook/assets/oncall/oncall-override-cover-user-shift-1.png" alt="Override covering a specific user's shift"><figcaption></figcaption></figure>
{% endtab %}
{% tab title="Cover everyone's shift" %}
The override takes over all on-call responsibilities for the selected time window. In the example below, James covers everyone's shifts from June 22nd, 2026 (9:00 AM) to June 29th, 2026 (9:00 AM).

<figure><img src="../.gitbook/assets/oncall/oncall-override-cover-everyone-shift-1.png" alt="Override covering everyone's shifts"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Overriding a group

When the period you are covering has [several people on call at once](multiple-people-on-call-at-once.md), the dialog asks what the override replaces before anything else:

| | What happens |
| --- | --- |
| **Replace one person** | The stand-in covers one position. Everyone else on call stays on call. |
| **Replace everyone on call** | One stand-in covers for all of them. Nobody else from that layer is on call for that period. |

Either way the number of people on call does not go up.

### Override one person from the calendar

Click a group on the calendar to open its details. Every position has its own row — who holds it, the position name, and an **Override** action for that one person. This is the quickest way to cover a single position without touching the rest of the group.

<!-- TODO screenshot: the group popover on the calendar with one row per position and the Override action on a row. Save as .gitbook/assets/oncall/positions/group-popover-override-1.png -->

If you override one position for part of a window, the group splits into before, during and after on the calendar — the same way a one-person shift has always split around an override.

### Removing it

When you remove an override, Spike tells you what comes back: one person, or everyone the rotation puts on call for that period.

## FAQs

### Can I add multiple overrides for the same time period?

Yes. If overrides overlap, the most recently added override takes precedence.

### Can one override cover several people?

One override always has one stand-in, but it can replace more than one person. Choose **Replace everyone on call** and that single stand-in covers everybody the layer puts on call for the period. To put several different stand-ins on call, add one override per position with **Replace one person**.

### Does an override add an extra person on call?

No. An override stands someone in for a place in the rotation. A layer that puts two people on call still puts two people on call during an override.

### What if the stand-in is already on call?

They are listed once, not twice, and the row is still marked as an override.

### Are notifications sent when an override is added or removed?

Yes. Team members involved in the override receive notifications about the change.

### Who can add or remove overrides?

Anyone without a Viewer role can add and delete overrides. This permission is fixed and cannot be customized.
