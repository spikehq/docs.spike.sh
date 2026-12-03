---
description: "Step-by-step guide to creating an escalation policy in Spike to define who gets alerted, and when, during an incident."
---

# How to create an escalation policy

{% hint style="info" %}
Not sure where to start? Spike offers escalation policy templates with pre-built configurations.
{% endhint %}

{% stepper %}
{% step %}
### Go to Escalations

Navigate to the [Escalations section](https://app.spike.sh/escalations) on the dashboard and click **New escalation**.

<figure><img src="../.gitbook/assets/escalations/escalations-create-policy-nav-1.png" alt="Escalations section on the Spike dashboard"><figcaption><p>Select Escalations from the sidebar.</p></figcaption></figure>
{% endstep %}
{% step %}
### Configure the policy

1. Give the policy a clear, identifiable name.
2. Add one or more escalation levels.
3. Set a timeout for each level. This is how long Spike waits before escalating to the next level if the incident isn't acknowledged or resolved.

<figure><img src="../.gitbook/assets/escalations/escalations-create-policy-example-1.png" alt="An example escalation policy in Spike"><figcaption><p>An example escalation policy with two levels.</p></figcaption></figure>

{% hint style="info" %}
Leave the time interval blank on the last escalation step.
{% endhint %}
{% endstep %}
{% step %}
### Save

Click **Save** to activate the policy.
{% endstep %}
{% endstepper %}

## Alert people on a schedule

When an alert in a step goes to an on-call schedule, a third dropdown appears after the schedule. It sets who on the schedule receives the alert. This matters when the schedule has [more than one person on call](../oncall-schedules/more-than-one-person-on-call.md).

- **Everyone on call** (the default): every person on call on the schedule receives the alert.
- **Round robin**: one person receives each alert, taking turns. Each new alert goes to the next person on call, in position order. If that person does not respond, nobody else on the schedule is alerted by this alert. The next escalation step takes over.
- **A specific position**: only the person in that position receives the alert, for example Primary. The list shows each position by its name, or as "Position 1", "Position 2" and so on.

Hover over the dropdown to see who it alerts right now.

Policies saved before this option existed alert everyone on call, as before.

### When nobody holds the position

If the step alerts a specific position and nobody holds it when the step runs, that alert goes to nobody. The other alerts in the step still go out, and the escalation moves to the next step as usual. This can happen during a gap, or when the layer on call has fewer people on call at once than the position number.

If no layer of the schedule has that position any more, the editor shows a warning on the alert. Pick another option or remove the alert.

### What the incident activity shows

The incident's activity log names who each alert went to:

- **Everyone on call**: one line for the step, for example "Email alert to Ana and Ben on Backend".
- **Round robin**: the line adds "by round robin".
- **A specific position**: the line names the position after the person, for example "Email alert to Ana Silva (Primary) on Backend".

When nobody holds the position, the activity log shows that the alert was not sent, with the reason `position-not-staffed`.

## Simultaneous alerts

To alert multiple people or channels at the same time, add them as separate alerts within the same escalation level. Avoid creating a new escalation level with a 0-minute interval. This is not the same as simultaneous alerting.

<figure><img src="../.gitbook/assets/escalations/escalations-create-policy-simultaneous-1.png" alt="Correct: multiple alerts within the same escalation level"><figcaption><p>Correct: multiple alerts within one escalation level.</p></figcaption></figure>
