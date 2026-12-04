---
description: Three ways to run Primary and Secondary on-call in Spike, and how to move from two schedules to one with two positions without losing coverage.
---

# Primary and Secondary on one schedule

Most teams running Primary and Secondary on-call set up two separate schedules and two escalation levels. That still works. Since a layer can put [several people on call at once](multiple-people-on-call-at-once.md), you can also run both from one schedule and one rotation.

This page covers which of the three shapes fits your team, and how to move to one schedule safely if that is the one you want.

## Which shape fits

```mermaid
flowchart TD
    Q1{"Same people taking<br>turns at both seats?"}
    Q1 -->|No| A["Option A<br>Keep two schedules"]
    Q1 -->|Yes| Q2{"Wake both<br>at once?"}
    Q2 -->|No| B["Option B<br>One schedule, staged"]
    Q2 -->|Yes| C["Option C<br>One schedule, together"]
```

{% tabs %}
{% tab title="A · Keep two schedules" %}
Two schedules, two rotations, two escalation levels — exactly what you have today.

This is the right answer when Primary and Secondary are genuinely **different rotations**: different people, different intervals, different handoff days, different timezones, or a secondary pool that is deliberately smaller and more senior.

Nothing to do. This setup is not deprecated and is not going anywhere.
{% endtab %}

{% tab title="B · Staged on one schedule" %}
One schedule, two positions, and two escalation levels that page position 1 then position 2.

The right answer when Primary and Secondary are the **same pool of people taking turns at two seats**. The escalation behaviour is identical to two schedules — the Primary gets paged, and the Secondary gets paged if nobody acknowledges in time — but there is one rotation to maintain instead of two, and one place that answers "who is on call".

See [the steps below](#move-to-one-schedule).
{% endtab %}

{% tab title="C · Paged together on one schedule" %}
One schedule, two positions, one escalation level.

For teams who want both people woken at once rather than staged. Follow the same steps below, but leave the escalation step on **Everyone on call** instead of splitting it across two levels.
{% endtab %}
{% endtabs %}

## Move to one schedule

Follow this in order. The archive comes last, deliberately.

{% stepper %}
{% step %}
### Set the number of people on call

On the schedule you are keeping, edit the layer and set **People on call at once** to 2.
{% endstep %}

{% step %}
### Name the positions

Name position 1 **Primary** and position 2 **Secondary**, in the position names card below the layers.
{% endstep %}

{% step %}
### Pick a handoff style

**One at a time** is usually right here: this week's Primary becomes next week's Secondary, which is how most teams describe what they already want. **All together** changes both people at the same handoff. See [how the rotation works](multiple-people-on-call-at-once.md#how-the-rotation-works).
{% endstep %}

{% step %}
### Repoint the escalation policy

Change level 1 to page **Position 1 (Primary)** and level 2 to page **Position 2 (Secondary)**, keeping the same delay between them. See [Who on a schedule gets paged](../escalations/who-on-a-schedule-gets-paged.md).

For option C, leave a single level on **Everyone on call** instead.
{% endstep %}

{% step %}
### Watch it through a handoff or two

Check the calendar and the strip above it read the way your team expects, and that the right person was paged for a real incident.
{% endstep %}

{% step %}
### Then archive the old secondary schedule

Only once the new shape has been through a handoff. Archive it rather than deleting it.
{% endstep %}
{% endstepper %}

{% hint style="danger" %}
Don't archive the old schedule first. An escalation step pointing at an archived schedule pages nobody.
{% endhint %}

## Before you archive the old schedule

- **Export its reports first if you report on secondary coverage separately.** On-call reports are written per schedule and per position, so the old secondary schedule's historic shifts stay attached to it.
- **Check the two member pools really are the same people.** If the two schedules have different members or different rotation intervals, collapsing them changes who is on call when. That is a scheduling change, not a migration — and it is a sign that option A is the right shape for your team.

## FAQs

### How do I set up Primary and Secondary on-call?

Either as two schedules with two escalation levels (option A), or as one schedule with two positions (options B and C). Use the chart above to pick, then follow the steps.

### Will my team notice the change?

They are on call for the same hours either way. What changes is that both names appear in one group on the calendar, shift notifications say who they are on call with and which position they hold, and the header counts both of them.

### Do I have to collapse my two schedules?

No. Option A is fully supported. Collapse them only when the two rotations are really the same people taking turns.

### Can I try it without touching my live setup?

Yes. Create a new schedule with the shape you want, watch the calendar preview, and archive it when you are done. Don't add it to an escalation policy while you are experimenting.

### What happens to overrides on the old schedule?

They stay with that schedule. Archiving it ends its coverage, so re-create any override that still matters on the schedule you kept.

## Related

* [Multiple people on call at once](multiple-people-on-call-at-once.md)
* [Who on a schedule gets paged](../escalations/who-on-a-schedule-gets-paged.md)
* [Layers in on-call schedules](introduction-to-layers-in-on-call-schedules.md)
