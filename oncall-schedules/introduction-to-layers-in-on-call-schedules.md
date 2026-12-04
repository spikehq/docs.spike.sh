---
description: Layers let you stack multiple on-call configurations within a single schedule. When two layers overlap, the higher-numbered layer takes over.
---

# Layers in on-call schedules

Each on-call schedule can have one or more layers. Every layer has its own members, rotation, handoff times, slots, and the number of people it puts on call at once. When two layers overlap, the higher-numbered layer takes over.

## Example: weekday and weekend coverage

This example has two layers:

- **Layer 1:** Daily rotation among 2 members, covering all days
- **Layer 2:** One person on-call each weekend, rotating weekly from Friday 6 PM to Monday 9 AM

Layer 1 is the base. One of the two members is on-call every day of the week.

<figure><img src="../.gitbook/assets/oncall/oncall-layers-layer1-setup-1.png" alt="Single layer on-call schedule with daily rotation"><figcaption><p>Layer 1: daily rotation among 2 members.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/oncall/oncall-layers-layer1-calendar-1.png" alt="Calendar view of a single-layer on-call schedule"><figcaption><p>Calendar view with Layer 1 only.</p></figcaption></figure>

Layer 2 covers weekends only. It runs from Friday 6 PM to Monday 9 AM with a weekly rotation.

<figure><img src="../.gitbook/assets/oncall/oncall-layers-layer2-setup-1.png" alt="Layer 2 on-call schedule for weekend coverage"><figcaption><p>Layer 2: weekend coverage from Friday 6 PM to Monday 9 AM.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/oncall/oncall-layers-two-layer-calendar-1.png" alt="Calendar view with two layers showing weekday and weekend coverage"><figcaption><p>Calendar with both layers: weekday and weekend coverage.</p></figcaption></figure>

Layer 2 was added so the members rotating on Layer 1 get a break over the weekend. Layer 2 overrides Layer 1 from Friday 6 PM to Monday 9 AM.

## How layers work

Layers are ordered sequentially. When two layers share overlapping time windows, the higher layer overrides the lower one. If Layer 1 and Layer 2 overlap, Layer 2 is active during that window. In a three-layer schedule, Layer 3 overrides both Layer 1 and Layer 2 wherever they overlap.

{% hint style="info" %}
Layer order matters. If your weekend layer is Layer 1 and your weekday layer is Layer 2, the weekend layer will never take effect because Layer 2 always takes precedence. There is no limit on the number of layers in a single schedule.
{% endhint %}

## How many people a layer puts on call

Each layer also decides **how many people it puts on call at the same time**, and how that group changes at a handoff. One person is the default. A layer can put several people on call at once, each holding a named position like Primary or Secondary.

The number belongs to the layer, so a weekday layer and a weekend layer can put different numbers of people on call. The **position names** belong to the schedule and are shared by every layer in it, so position 1 means the same thing whichever layer is currently on call.

See [Multiple people on call at once](multiple-people-on-call-at-once.md).

## FAQs

### Can I add a layer temporarily?

Yes. You can also use [on-call overrides](override-an-on-call.md) for short-term coverage changes.

### How many layers can I add?

There is no limit. That said, too many layers can make the schedule hard to follow.

### How many members can be added in one layer?

There is no limit.

### How many people can one layer put on call at once?

As many as it has members, and no more — a layer with two members cannot put three people on call. See [Multiple people on call at once](multiple-people-on-call-at-once.md).
