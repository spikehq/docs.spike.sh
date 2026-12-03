---
description: Put more than one person on call at the same time in a layer, give each position a name, and choose how the group changes at a handoff.
---

# More than one person on call

A layer can put more than one person on call at the same time. Each person holds a position, for example Primary and Secondary. Escalation policies can alert everyone on call, one person in turn, or one position.

## When to use it

- You want a primary and a secondary on call at the same time.
- An incident needs two skills at once, for example a backend engineer and a database engineer.
- A new team member shadows an experienced one during their shift.
- A whole team is on call together during a launch or a migration.

If one person on call at a time works for you, you do not need to change anything.

## Set how many people are on call at once

1. Open your [on-call schedule](https://app.spike.sh/on-calls) and edit it.
2. In a layer, add the members first.
3. Under the members, set **On call at once**.
4. Save the schedule.

The number can go up to the number of members in the layer. A gap is not a member. Each layer has its own number, so Layer 1 can have two people on call at once while Layer 2 has one.

When **On call at once** equals the number of members, everyone in the layer is always on call. The layer does not rotate, so its rotation and handoff time have no effect.

## Name the positions

Positions are numbered Position 1, Position 2 and so on. You can give each one a name in the **Position names** card under the layers. For example, name Position 1 "Primary" and Position 2 "Secondary".

Position names belong to the schedule, not to a layer. Position 1 has the same name on whichever layer is on call. The schedule has as many positions as its busiest layer. If Layer 1 puts two people on call at once and Layer 2 puts three, the schedule has three positions.

A position without a name shows as "Position 1", "Position 2" and so on.

You can rename a position later. Escalation policies store the position number, not its name, so a rename does not change who they alert.

## At handoff: together or one at a time

When a layer has more than one person on call and fewer than all its members, **At handoff** sets how the group changes:

- **All together**: the whole group changes at each handoff.
- **One at a time**: one person changes at each handoff. The person who has been on call the longest leaves and the next member joins.

Example: a weekly layer with Ana, Ben, Cleo and Dev, and 2 on call at once.

| Week | All together | One at a time |
| ---- | ------------ | ------------- |
| 1    | Ana, Ben     | Ana, Ben      |
| 2    | Cleo, Dev    | Ben, Cleo     |
| 3    | Ana, Ben     | Cleo, Dev     |
| 4    | Cleo, Dev    | Dev, Ana      |

With **One at a time**, someone who was already on call always stays for the next shift. Use it when you want the group to share context across handoffs.

With **All together**, positions follow the member order: in week 1, Ana holds Position 1 and Ben holds Position 2. With **One at a time**, positions follow the order in which people joined the group. In week 2, Ben moves to Position 1 because Ana left.

## Overrides

When you add an [override](override-an-on-call.md) to a shift with more than one person on call, Spike asks what the override replaces:

- **Replace one person**: the stand-in covers one position. Everyone else stays on call.
- **Replace everyone on call**: one stand-in covers for the whole group. Nobody else from that layer is on call for that period.

When you remove an override for one person, the person they stood in for goes back on call. Everyone else in the group stays on call.

## Escalations

An escalation policy step that alerts an on-call schedule can choose who on the schedule it alerts: everyone on call, one person in turn by round robin, or one position. See [How to create an escalation policy](../escalations/how-to-create-an-escalation-policy.md#alert-people-on-a-schedule).

## Shift notifications

[Shift notifications](notifications-for-on-call-shifts.md) name the other people on call:

- A personal notification adds one sentence, for example "As Primary, with Ben and Cleo." When the position has no name, it reads "With Ben and Cleo."
- Slack, Microsoft Teams and Discord name the position after the person, for example "Ana Silva is on-call for Backend as Primary".
- The webhook payload lists everyone on call in `users`, and each shift carries its `position` and `positionLabel`.

## Plans

More than one person on call at once is available on the Business, Enterprise and Early adopter plans, and during the free trial. It is not available on the Starter plan or the AppSumo plans.

If your organisation moves to a plan without it, layers that already have more than one person on call keep working as before. They still show on the calendar, send shift notifications and receive alerts. Until you upgrade, you cannot:

- add a layer with more than one person on call;
- change **On call at once**, the position names or **At handoff** on those layers;
- remove members so that a layer has fewer members than people on call at once.

## People on call alone

Nothing changes for a layer with one person on call. Its calendar, notifications and alerts work as before.

## For developers: API changes

The [Spike API](https://docs.spike.sh/spike-api-docs) lists everyone on call:

- `activeShifts` lists everyone on call now, in position order.
- `nextShifts` lists everyone on call next, in position order.
- Each entry has a `position` (0-based, so Position 1 is `0`) and a `positionLabel`.
- A layer has `concurrency` (people on call at once), `positionLabels` and `positionHandoff` (`together` or `staggered`).
- A schedule has `positionLabels`, the names of its positions. `POST /on-calls` and `PUT /on-calls/{id}` accept it. On `PUT`, leaving it out keeps the names and `[]` clears them.

{% hint style="warning" %}
On 8 March 2027, Spike will remove three keys from every API response. They only show the first position.

- `activeShift`: read `activeShifts` instead. Its first entry is the same shift.
- `nextShift`: read `nextShifts` instead. Its first entry is the same shift.
- `usernameOfOnCallPerson`: build the names from `activeShifts`. Take `user.firstName` of each entry, in order, and join them with a comma.

Update your scripts and integrations before that date.
{% endhint %}

The `activeShift` key of `GET /on-calls/am-i-on-call` is also deprecated and will be removed in a future release. Spike will announce the date. Read `activeOncallShifts` instead: it lists the person's own shifts that are on call now, each with its `oncall`, `position` and `positionLabel`. To see who else is on call on one of those schedules, read `activeShifts` from `GET /on-calls/{id}`.

## FAQs

### Who does a call routing number ring when more than one person is on call?

It rings the person in Position 1.

### Who does a playbook assign a Linear issue to when more than one person is on call?

It assigns the issue to the person in Position 1.

### How many people can be on call at once?

Up to the number of members in the layer.

### Can each layer have a different number of people on call?

Yes. Each layer has its own **On call at once**. Position names are shared by every layer of the schedule.

## Related

* [Layers in on-call schedules](introduction-to-layers-in-on-call-schedules.md)
* [Override an on-call](override-an-on-call.md)
* [How to create an escalation policy](../escalations/how-to-create-an-escalation-policy.md)
* [Notifications for on-call shifts](notifications-for-on-call-shifts.md)
