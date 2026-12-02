---
description: Put several people on call at the same time in one rotation, in named positions like Primary and Secondary, instead of running a second on-call schedule.
---

# Multiple people on call at once

A layer used to put exactly one person on call. It can now put several people on call at the same time, each holding a named **position** — Primary, Secondary, Tertiary, or whatever your team calls them.

This replaces the usual workaround of running a second schedule for a secondary. One rotation, one place that answers "who is on call", and an [escalation policy that can page one position, everyone, or take turns](../escalations/who-on-a-schedule-gets-paged.md).

{% hint style="info" %}
Nothing changes on your existing schedules. Every layer starts at one person on call, and a layer you never change rotates, pages and records shifts exactly as it did before.
{% endhint %}

## A position is a seat, not a person

The rotation decides who sits in each seat, the same way it has always decided who is on call.

- **Position 1** is always position 1, whichever layer is currently on call. That is why the names belong to the **schedule** and are shared by every layer in it.
- An escalation policy stores a position's **number**, never its name. Renaming "Secondary" to "Backup" never breaks a policy.
- A position is not a rank or a permission. Someone in position 2 has the same access they always had.

<!-- TODO screenshot: the layer form showing the People on call at once stepper, the "of M" ceiling, and the At handoff control. Save as .gitbook/assets/oncall/positions/layer-form-1.png -->

## Set it up

Open your [on-call schedule](https://app.spike.sh/on-calls), edit it, and find these under the layer's member list.

### People on call at once

A stepper. Default **1**. The `of N` beside it is the ceiling: a layer cannot put more people on call than it has members. A layer with two members cannot put three people on call.

If you remove a member and the layer drops below its number, Spike lowers the number for you, says so inline, and offers **Undo**.

### At handoff

Spike only asks when the layer puts more than one person on call **and** has members left over — with one person there is no group, and when everyone is always on call nobody ever hands off. See [How the rotation works](#how-the-rotation-works).

### Position names

One row of fields in its own card below the layers, because the names belong to the schedule rather than to each layer. You get one field per position the busiest layer puts on call at once.

Names are optional. An unnamed position shows as "Position 2" everywhere it appears.

{% hint style="success" %}
Spike suggests **Primary**, **Secondary** and **Tertiary**. Use your own words if your team has them — the names are free text and only cosmetic.
{% endhint %}

<!-- TODO screenshot: the Position names card below the layers, with Primary and Secondary filled in. Save as .gitbook/assets/oncall/positions/position-names-1.png -->

## How the rotation works

The layer's members are a cycle, exactly as before. The rotation walks that cycle and fills the group.

These examples use one layer with four members — Aditi, Damanpreet, Marco and Carolina, in that order — putting **2 people on call at once** on a weekly rotation.

{% tabs %}
{% tab title="All together" %}
The whole group changes at each handoff.

```mermaid
flowchart LR
    W1["Week 1<br>Aditi + Damanpreet"] --> W2["Week 2<br>Marco + Carolina"]
    W2 --> W3["Week 3<br>Aditi + Damanpreet"]
    W3 --> W4["Week 4<br>Marco + Carolina"]
```

Each person is on call every other week, and everyone on call changes at the same moment. This is the default.
{% endtab %}

{% tab title="One at a time" %}
The longest-serving person leaves, the next person joins.

```mermaid
flowchart LR
    W1["Week 1<br>Aditi + Damanpreet"] --> W2["Week 2<br>Damanpreet + Marco"]
    W2 --> W3["Week 3<br>Marco + Carolina"]
    W3 --> W4["Week 4<br>Carolina + Aditi"]
```

There is always one person who was already on call before the handoff, so nobody inherits an incident cold. Damanpreet carries week 1 into week 2; Marco carries week 2 into week 3.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
With **one at a time**, the rotation interval is how often **the group changes**, not how long one person is on call. On a weekly rotation with 2 people on call, each person is on call for two weeks, overlapping with the person before and the person after.
{% endhint %}

A person who stays on call across a handoff keeps **one continuous shift**. They don't get a fresh "your shift has started" notification at every handoff, and reports show one shift rather than two.

### When everyone is always on call

Set the number to the layer's member count and the layer is **all hands**: everybody is always on call, the layer never rotates, and the handoff time and rotation interval stop having any effect. The form says so, and so does this page.

### Gaps

A gap — a deliberate "nobody is on call" slot you add to a layer with **Add gap** — is still a whole period with nobody on call, and a group carries across it. With three members, 2 people on call and a gap in the cycle, the walk runs: Aditi + Damanpreet, gap, Marco + Aditi, Damanpreet + Marco, gap, and so on.

Nobody is ever an empty seat inside a group. Either the group has people in it, or the period is a gap.

## Where everyone on call shows up

### The calendar

Everyone on call in the same window arrives as one **group**, and every view draws groups rather than individual shifts.

- **Month** — one band per group, at the height of a normal shift pill, with first names in position order and the handoff time where the band starts. You read as **You**, in emerald.
- **Week and day** — one full-width block per group, with a face and a first name per line. Only *different layers* sharing the same hours split into columns.

Click a group to open its details: the days, the handoff time, the layer, the schedule, and then one row per position in position order — who holds it, the position name, any override, and an **Override** action for that one person.

<!-- TODO screenshot: the month calendar with a two-person group band, and the group popover open showing one row per position. Save as .gitbook/assets/oncall/positions/calendar-group-1.png -->

### Above the calendar

- Two to five people: faces, first names, and "3 on call now".
- Six or more: "8 people on call", broken down by position name, or by layer when positions are unnamed.

**Up next** is the next moment the set of people on call changes, skipping gaps and handoffs that change nobody. One arrival still reads "Marco up next"; anything larger reads "Next change in 4 hours · Carolina & Marco".

### The header

The on-call indicator counts **people, not schedules** — three people on one schedule reads "3 on-call". It puts you first, then orders by schedule and position. A named position joins the sub-line, for example "Customer support · Primary".

### Reports

Historic shifts are recorded per position, so a group of three produces three rows in [on-call reports](https://app.spike.sh/on-calls). Each row carries its position.

## Overrides

An override **stands someone in for a place in the rotation. It never adds an extra person on call.**

When the period has a group, the override dialog asks what it replaces — one position, or everyone on call for that period. See [On-call overrides](override-an-on-call.md).

## Which plans include it

Business plan and higher, including trials. Starter does not include it.

**The plan affects changes only, never what is already running.** If your plan does not include multiple people on call at once:

- Every layer you already have keeps working exactly as it is. The calendar, the header, paging, shift notifications and webhooks all see every position. Nothing is clamped and nobody silently drops off call.
- What you cannot do is **change** it: raise a layer above one person, or change the number, names or handoff style of a layer that is already above one. Those controls are read-only, with the note *"This layer keeps running with N people on call at once. Upgrade to change its positions or add new ones."*
- You also cannot leave such a layer with fewer members than it has positions.

## FAQs

### Can two people be on call at the same time?

Yes. Set **People on call at once** on the layer to 2 and both people are on call for the same window, each holding a position. Your escalation policy then decides whether to [page both of them, take turns, or page one position](../escalations/who-on-a-schedule-gets-paged.md).

### Does this change my existing on-call schedules?

No. Every layer defaults to one person on call, and nothing was migrated. A layer you never change rotates and pages exactly as it did before, and every escalation policy saved before this feature means "everyone on call" — which on a one-person schedule is the same one person it always paged.

### How many people can be on call at once?

As many as the layer has members. There is no separate limit.

### Do I have to name the positions?

No. An unnamed position shows as "Position 1", "Position 2" and so on. Names only make escalation policies and notifications easier to read.

### Does renaming a position break my escalation policy?

No. A policy stores the position's number, not its name.

### Can different layers have different numbers of people on call?

Yes. The number and the handoff style belong to each layer. The **names** are shared by the whole schedule, so position 1 means the same thing whichever layer is on call.

### What happens if a layer has fewer people than my policy expects?

If a policy pages a position the schedule no longer has, nobody is paged for that step, the skip is recorded on the incident, and escalation carries on to the next level on its normal timer. The escalation policy editor flags the stale position before an incident finds it.

### Does cloning a schedule keep all this?

Yes. A clone keeps the number of people on call, the handoff style and the position names.

## Related

* [Who on a schedule gets paged](../escalations/who-on-a-schedule-gets-paged.md)
* [Primary and Secondary on one schedule](primary-and-secondary-on-call.md)
* [Layers in on-call schedules](introduction-to-layers-in-on-call-schedules.md)
* [On-call overrides](override-an-on-call.md)
