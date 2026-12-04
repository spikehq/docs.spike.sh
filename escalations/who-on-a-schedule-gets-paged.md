---
description: An escalation step that targets an on-call schedule can page everyone on call, take turns between them with round robin, or page one named position.
---

# Who on a schedule gets paged

When an escalation step targets an on-call schedule that has [several people on call at once](../oncall-schedules/multiple-people-on-call-at-once.md), the step needs to know which of them to alert. The control sits next to the schedule in the step.

<!-- TODO screenshot: an escalation step with an on-call schedule selected and the who-to-alert control open, showing Everyone on call, Round robin and a position list. Save as .gitbook/assets/escalations/escalations-oncall-mode-1.png -->

## The three modes

| | Who gets this alert | Who is on call | Reach for it when |
| --- | --- | --- | --- |
| **Everyone on call** | Everybody on call, at once | Everybody | You want every pair of eyes on it immediately |
| **Round robin** | One person, next in turn | Everybody | You want to share the alert load without changing who is on duty |
| **A position** | Whoever holds that one seat | Everybody | You want staged escalation: Primary first, Secondary after a delay |

All three leave **who is on call** untouched. They only decide who this step alerts.

The examples below use one schedule with three people on call at once — **A** in position 1 (Primary), **B** in position 2 (Secondary) and **C** in position 3 (Tertiary).

{% tabs %}
{% tab title="Everyone on call" %}
Pages everyone on call, in position order. This is the default.

```mermaid
flowchart LR
    I([Incident]) --> L["Level 1<br>Everyone on call"]
    L --> P1["A<br>Primary"]
    L --> P2["B<br>Secondary"]
    L --> P3["C<br>Tertiary"]
```

All three are alerted at the same moment and all three become assignees on the incident. For a schedule with one person on call, that is one person — exactly as before.

{% hint style="info" %}
Every escalation policy saved before this feature means **everyone on call**. Nothing was migrated, and a policy with no mode stored is read this way.
{% endhint %}
{% endtab %}

{% tab title="Round robin" %}
Pages **one person per alert, taking turns**.

```mermaid
flowchart LR
    I1([Incident 1]) --> T1["A<br>Primary"]
    I2([Incident 2]) --> T2["B<br>Secondary"]
    I3([Incident 3]) --> T3["C<br>Tertiary"]
    I4([Incident 4]) --> T4["A<br>Primary — back to the start"]
```

A, B and C are **all still on call** the whole time. Round robin shares the alerts out between them; it does not hand the pager from one to the next.

Two things worth knowing before you use it:

- **The turn order belongs to the schedule, not to the policy.** Two different policies that both page this schedule in round robin share one counter, so they share one queue of turns.
- **An acknowledgement timeout moves to the next person.** When nobody acknowledges and the step runs again, the re-page goes to the next person in turn, not back to the same one.
{% endtab %}

{% tab title="A position" %}
Pages whoever holds that position right now.

```mermaid
flowchart LR
    I([Incident]) --> L1["Level 1 pages Position 1<br>Primary — A"]
    L1 -->|"Not acknowledged<br>in 5 minutes"| L2["Level 2 pages Position 2<br>Secondary — B"]
```

This is how you get staged escalation on **one** schedule: level 1 pages the Primary, and level 2 pages the Secondary after your interval. Both people are on call the whole time; only the alert is staged.

If nobody holds the position — the layers shrank below it — nobody is paged for that step, the skip is recorded on the incident as "this schedule no longer has this position", and escalation carries on to the next level on its normal timer.

{% hint style="warning" %}
The escalation policy editor marks a position no schedule layer fills any more, so you see it before an incident does. The policy still saves unchanged.
{% endhint %}
{% endtab %}
{% endtabs %}

## What every mode shares

- **Hover the control to see who it would alert right now** — `A, B, and C` for everyone, `A → B → C` for round robin, and the current holder for a position.
- **Everyone the mode alerts becomes an assignee** on the incident.
- **The step keeps its place, its wait and its assignee** whenever the schedule has anybody on call. The only person-level skip is a position nobody holds.
- **A delayed step alerts whoever is on call when it fires**, not whoever was on call when the incident arrived.
- **Changing a step's target clears the mode.** A person or a channel cannot carry one — only a schedule can.

{% hint style="info" %}
If the whole schedule has nobody on call — every layer is in a [break](../oncall-schedules/pause-the-rotation.md), or a gap — the step finds nobody and is skipped, which is how it has always behaved.
{% endhint %}

## FAQs

### How do I page the Secondary if the Primary doesn't respond?

Use two levels on the same schedule. Set level 1 to page **Position 1** and level 2 to page **Position 2**, with your usual timeout between them. Walk through it on [Primary and Secondary on one schedule](../oncall-schedules/primary-and-secondary-on-call.md).

### Does round robin change who is on call?

No. Everyone in the group stays on call for their whole shift. Round robin only decides which one of them this alert goes to.

### Why did round robin skip someone?

The counter belongs to the schedule, so another escalation policy pointing at the same schedule also advanced it. An acknowledgement timeout advances it too — a re-page goes to the next person rather than repeating the last one.

### What happens if I rename a position?

Nothing. A step stores the position's number, not its name.

### Can I page two specific positions in the same level?

Yes. Add the schedule twice in the same level, once per position. To alert everyone instead, **Everyone on call** is simpler.

### Do my old escalation policies still work the same way?

Yes. They are read as **Everyone on call**, which on a one-person schedule is the same single person they always paged.

## Related

* [Multiple people on call at once](../oncall-schedules/multiple-people-on-call-at-once.md)
* [Primary and Secondary on one schedule](../oncall-schedules/primary-and-secondary-on-call.md)
* [How to create an escalation policy](how-to-create-an-escalation-policy.md)
